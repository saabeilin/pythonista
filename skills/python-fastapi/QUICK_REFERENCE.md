# FastAPI Quick Reference

Fast lookup during implementation.

---

## Class Controller Skeleton (codegen path)

```python
class XxxController(BaseXxxController):        # base is generated
    def __init__(self, some_service: SomeService) -> None:
        super().__init__()                     # base builds self.router
        self._some_service = some_service      # constructor-injected once

    async def get_thing(
        self, thing_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> ThingResponse:
        thing = await self._some_service.get(auth.user_id, thing_id)
        return ThingMapper.to_dto(thing)
```

## Generated Base Skeleton (read-only, do not write by hand)

```python
class BaseXxxController:
    def __init__(self) -> None:
        self.router = APIRouter(prefix="/things", tags=["things"])
        self.router.add_api_route("", self.list_things, methods=["GET"],
                                  response_model=list[ThingResponse])
        self.router.add_api_route("/{thing_id}", self.get_thing, methods=["GET"],
                                  response_model=ThingResponse)
        self.router.add_api_route("", self.create_thing, methods=["POST"],
                                  response_model=ThingResponse, status_code=201)

    async def get_thing(self, thing_id: str,
                        auth: AuthContext = Depends(get_auth_context)) -> ThingResponse:
        raise NotImplementedError
```

## Function Controller Skeleton (no-codegen path)

```python
router = APIRouter(prefix="/things", tags=["things"])

@router.get("/{thing_id}", response_model=ThingResponse)
async def get_thing(
    thing_id: str,
    auth: AuthContext = Depends(get_auth_context),
    service: ThingService = Depends(get_thing_service),
) -> ThingResponse:
    thing = await service.get(auth.user_id, thing_id)
    return ThingMapper.to_dto(thing)
```

---

## Handler with Request Body

```python
async def create_thing(
    self, body: CreateThingRequest, auth: AuthContext = Depends(get_auth_context),
) -> ThingResponse:
    thing = await self._some_service.create(auth.user_id, body)
    return ThingMapper.to_dto(thing)
```

The typed `body` param is validated by FastAPI → bad payloads become 422 for
free. No `model_validate` call needed.

---

## Composition Root (synchronous)

```python
class Container:
    def __init__(self, settings: Settings) -> None:
        self._engine = create_engine(settings.database_url)   # sync, lazy connect
        self.some_service = SomeService(PostgresSomeRepository(self._engine))

    async def aclose(self) -> None:                           # only if it owns resources
        await self._engine.dispose()


def build_container(settings: Settings) -> Container:
    return Container(settings)
```

## Thin Depends Adapter

```python
def get_some_service(request: Request) -> SomeService:
    return request.app.state.container.some_service
```

---

## App: wire in create_app, lifespan only for resources

```python
def _resource_lifespan(container: Container):
    @contextlib.asynccontextmanager
    async def lifespan(app: FastAPI):
        yield
        await container.aclose()          # teardown only — never wiring
    return lifespan


def create_app(settings: Settings | None = None) -> FastAPI:
    container = build_container(settings or Settings())       # sync wiring
    # lifespan attached only because this container owns resources:
    app = FastAPI(title="myservice", lifespan=_resource_lifespan(container))
    app.state.container = container
    register_exception_handlers(app)
    app.include_router(XxxController(container.some_service).router)
    return app

# Resource-free container? Drop the lifespan:
#     app = FastAPI(title="myservice")
```

---

## Auth Dependency

```python
async def get_auth_context(request: Request) -> AuthContext:
    token = request.headers.get("Authorization", "")
    if not token.startswith("Bearer "):
        raise HTTPException(status_code=403, detail="Missing auth token")
    return AuthContext(user_id=token.removeprefix("Bearer ").split(":")[0], scopes=[...])
```

---

## Exception Handlers

```python
def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(NotFoundError)
    async def _nf(request, exc): 
        logger.info("Not found: %s", exc)
        return JSONResponse(status_code=404, content={"error": str(exc)})

    @app.exception_handler(ForbiddenError)
    async def _fb(request, exc):
        logger.warning("Forbidden: %s", exc)
        return JSONResponse(status_code=403, content={})
```

---

## Mapper Skeleton

```python
class XxxMapper:
    @classmethod
    def to_dto(cls, obj: DomainModel) -> XxxResponse:
        return XxxResponse(id=str(obj.id), status=obj.status, created_at=obj.created_at)
```

---

## Status Codes: Who Owns Them

```
200  default — return the DTO
201  status_code=201 on the route — return the DTO
204  status_code=204 on the route — return None
404  raise NotFoundError            (mapped centrally)
403  raise ForbiddenError           (mapped centrally, empty body)
409  raise ConflictError            (mapped centrally)
422  raise DomainValidationError, or let FastAPI reject a bad typed body
```

Never return 401 from a controller. Never `model_dump` in a controller.

---

## Test Fixture (override auth, fake service)

```python
@pytest.fixture
def client(fake_service):
    app = FastAPI()
    register_exception_handlers(app)
    app.include_router(XxxController(fake_service).router)
    app.dependency_overrides[get_auth_context] = lambda: TEST_AUTH
    return TestClient(app)
```

---

## Codegen Commands

```bash
# Regenerate DTOs and controller base from the spec.
# Exact generators/flags vary by project — check the project README.
<dto-generator>        --input openapi.yaml --output dtos.py
<controller-generator> --input openapi.yaml --output controllers/
```

---

## Checklist

```
- [ ] Spec updated before changing request/response shape
- [ ] dtos.py + *_controller_base.py regenerated; not edited by hand
- [ ] Object graph in Container; Depends adapters construct nothing
- [ ] Class controller: services via __init__ on self; Depends only for auth/uow
- [ ] Controllers + routers mounted in create_app(), synchronously
- [ ] lifespan only if the container owns resources; then teardown-only (never on_event)
- [ ] auth via Depends(get_auth_context); no 401
- [ ] authorization via domain ForbiddenError; exceptions mapped centrally
- [ ] return DTO + response_model; no model_dump in controllers
- [ ] ruff check + ty check pass
```
</content>
