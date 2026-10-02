# Sanic Quick Reference

Fast lookup during implementation.

---

## Handler Skeleton

```python
async def _verb_noun(self, request: sanic.Request) -> sanic.response.HTTPResponse:
    # 1. Auth — always first
    auth_context = get_auth_context(request)

    # 2. Service call — always guarded
    async with handle_service_exceptions(logger):
        result = await self.ctx.some_service.do_thing(
            auth_context=auth_context,
            entity_id=id_,
        )

    # 3. Authorisation check (if ownership matters)
    if result.owner_id != auth_context.user_id:
        logger.warning("User %s not authorised for %s", auth_context.user_id, id_)
        return sanic.json({}, status=403)

    # 4. Map + serialise
    presentation = SomeMapper.to_presentation(result)
    return sanic.json(presentation.model_dump(mode="json"), status=200)
```

---

## Handler with Path Parameter

```python
async def _get_order(self, request: sanic.Request, id_: str) -> sanic.response.HTTPResponse:
    auth_context = get_auth_context(request)
    async with handle_service_exceptions(logger):
        order = await self.ctx.order_service.get(auth_context=auth_context, order_id=id_)
    return sanic.json(OrderMapper.to_presentation(order).model_dump(mode="json"), status=200)
```

---

## Handler with Request Body

```python
async def _create_order(self, request: sanic.Request) -> sanic.response.HTTPResponse:
    auth_context = get_auth_context(request)
    body = CreateOrderRequest.model_validate(request.json)
    async with handle_service_exceptions(logger):
        order = await self.ctx.order_service.create(
            auth_context=auth_context,
            sku=body.sku,
            quantity=body.quantity,
        )
    return sanic.json(OrderMapper.to_presentation(order).model_dump(mode="json"), status=201)
```

---

## Blueprint Class Skeleton

```python
class XxxApi(XxxBlueprint):  # XxxBlueprint is generated
    def __init__(
        self,
        name: str,
        some_service: SomeService,
        **kwargs: typing.Any,
    ) -> None:
        super().__init__(name=name, **kwargs)
        self.ctx.some_service = some_service

    async def _list_things(self, request: sanic.Request) -> sanic.response.HTTPResponse:
        ...

    async def _get_thing(self, request: sanic.Request, id_: str) -> sanic.response.HTTPResponse:
        ...
```

---

## Mapper Skeleton

```python
class XxxMapper:
    @classmethod
    def to_presentation(cls, domain_obj: DomainModel) -> PresentationSchema:
        return PresentationSchema(
            id=str(domain_obj.id),
            status=domain_obj.status,
            created_at=domain_obj.created_at,
        )
```

---

## Response Status Codes

```python
sanic.json(data.model_dump(mode="json"), status=200)   # retrieved
sanic.json(data.model_dump(mode="json"), status=201)   # created
sanic.json({}, status=204)                              # deleted / no content
sanic.json({}, status=403)                              # forbidden
sanic.json([p.model_dump(mode="json") for p in list_], status=200)  # list
```

---

## Not-Found Check (no exception)

```python
entity = await self.ctx.service.find(entity_id)
if entity is None:
    return sanic.json({"error": "not found"}, status=404)
```

---

## Codegen Commands

```bash
# Regenerate schemas
datamodel-codegen \
  --input openapi.yaml \
  --input-file-type openapi \
  --output schemas.py \
  --use-annotated \
  --field-constraints

# Regenerate blueprint stub (check project README for exact flags)
tessl-gen blueprint openapi.yaml --out blueprints/xxx_blueprint.py
```

---

## Checklist

```
- [ ] Spec updated before changing request/response shape
- [ ] Schemas regenerated after spec change
- [ ] Blueprint base regenerated after spec change
- [ ] get_auth_context(request) is first line of every handler
- [ ] All service calls inside handle_service_exceptions(logger)
- [ ] Domain objects mapped via XxxMapper.to_presentation()
- [ ] model_dump(mode="json") on all responses
- [ ] Generated files not edited by hand
- [ ] ruff check + ty check pass
```
