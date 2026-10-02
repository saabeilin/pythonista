# FastAPI vs. Sanic — What Changes and Why

Both skills are contract-first with the same domain architecture (composition
root, thin controllers, mappers, domain exceptions). The framework seam is
where they differ. If you have Sanic muscle memory, these are the reflexes to
retrain — each change is idiomatic FastAPI, not a stylistic whim.

| Concern | Sanic | FastAPI | Why the FastAPI way |
|---|---|---|---|
| Auth | `get_auth_context(request)` as the mandatory first line | `auth: AuthContext = Depends(get_auth_context)` in the signature | FastAPI resolves dependencies before the body runs and lets tests override them via `app.dependency_overrides`. A first-line call is invisible to the framework and awkward to stub. |
| Service errors | `async with handle_service_exceptions(logger)` around every call | App-level `@app.exception_handler(DomainError)` registered once | FastAPI has a native exception-to-response mechanism. Registering it once removes per-call wrapping and puts the status map in one auditable place. |
| Response body | `sanic.json(dto.model_dump(mode="json"), status=...)` | `return dto`; `response_model=...` on the route | `response_model` validates *and* serialises, and enforces the contract (undeclared fields cannot leak). Manual `model_dump` bypasses that guarantee. |
| Authorization | Ownership `if` in the handler → `sanic.json({}, status=403)` + warning | Domain service raises `ForbiddenError` → exception handler maps to 403 + warning | Ownership is a domain rule. Pushing it into the service keeps controllers as pure adapters and centralises the log. |
| Controller | `Blueprint` subclass; services on `self.ctx`; routes via generated `add_route` | Class with `self.router = APIRouter()`; services on `self._x`; routes via generated `add_api_route` | FastAPI routes are `APIRouter`-based. Binding routes to bound methods lets path params, bodies, and `Depends` work on instance methods. |
| Request body | `Model.model_validate(request.json)` inside the handler | Typed parameter `body: CreateOrderRequest` | A typed Pydantic parameter is validated by FastAPI before the body runs; invalid payloads become 422 automatically. |
| Wiring (composition root) | `@app.before_server_start` listener builds services *and* mounts blueprints | Synchronous `build_container()` + controller/router mounting in `create_app()` | Wiring is pure construction — no event loop needed. Keeping it out of `lifespan` means routes exist at build time (correct `/openapi.json`, testable without startup). |
| Resource lifecycle | folded into `before_server_start` / `after_server_stop` | a *minimal* `lifespan`, present only if the container owns resources | `lifespan` earns its place solely for async open/close of pools etc. If the container is resource-free, there is no `lifespan` at all. `@app.on_event` is deprecated regardless. |
| Path param syntax | `"/orders/<id_:str>"`, handler arg `id_` | `"/orders/{order_id}"`, handler arg `order_id` | Framework routing syntax. |

## What stays the same

- Spec is the source of truth; DTOs and controller stubs are generated and
  read-only; engineers implement a subclass.
- The object graph is assembled by hand in a composition root, not by a DI
  library, and the domain layer imports no web framework.
- Mappers are stateless classes with classmethods; domain objects never
  serialise directly.
- Business logic lives in domain services; controllers are adapters.
- `%`-style logging, module-level `logging.getLogger(__name__)`, `ruff` + `ty`.

## The one genuinely tricky bit

On the class-controller path, services are **constructor-injected once** at
composition time — they do **not** arrive through `Depends`. Only per-request
values (auth, a unit of work) use `Depends`. This is the concrete meaning of
"domain DI via the composition root, framework DI for request scope." If you
find yourself writing `Depends(get_order_service)` inside a class controller,
stop — that service should already be on `self`.
</content>
