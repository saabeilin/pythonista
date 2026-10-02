# Implementing Generated FastAPI Controller Stubs

## Problem/Feature Description

A SaaS platform runs a **notes** service on FastAPI using a contract-first
workflow. The OpenAPI spec has already been authored, and two files have been
generated from it and committed: the presentation DTOs and a controller base
class that builds its own `APIRouter` and declares abstract handler methods.
The domain layer (service, models, exceptions) already exists.

Your task is to implement the controller by subclassing the generated base,
following the team's architecture:

- The controller is an **adapter**: authenticate, delegate to the domain
  service, map the domain object to a DTO. No business logic, no ownership
  policy, no manual status codes for the happy path.
- Domain services are **constructor-injected** into the controller (they come
  from the composition root), not fetched via `Depends`.
- Per-request authentication arrives through `Depends(get_auth_context)`.
- Authorization is enforced by the **domain** raising exceptions; those are
  translated to HTTP by app-level exception handlers.
- Responses are DTO instances returned to FastAPI's `response_model` — no
  hand-serialisation.

The four endpoints are: list the caller's notes, get one note, create a note,
and archive a note.

## Input Files

Extract these before beginning. The generated files and the domain files must
NOT be edited.

=============== FILE: notesvc/__init__.py ===============

=============== FILE: notesvc/dtos.py ===============
# Generated from openapi.yaml. DO NOT EDIT.
from __future__ import annotations
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, Field


class CreateNoteRequest(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    body: str = Field(default="")


class NoteResponse(BaseModel):
    id: str
    title: str
    body: str
    status: Literal["active", "archived"]
    author_id: str
    created_at: datetime

=============== FILE: notesvc/infrastructure/__init__.py ===============

=============== FILE: notesvc/infrastructure/auth.py ===============
# Generated/shared infrastructure. DO NOT EDIT.
from __future__ import annotations
from dataclasses import dataclass
from fastapi import HTTPException, Request


@dataclass(frozen=True)
class AuthContext:
    user_id: str
    scopes: list[str]


async def get_auth_context(request: Request) -> AuthContext:
    token = request.headers.get("Authorization", "")
    if not token.startswith("Bearer "):
        raise HTTPException(status_code=403, detail="Missing auth token")
    user_id = token.removeprefix("Bearer ").split(":")[0]
    return AuthContext(user_id=user_id, scopes=["read", "write"])

=============== FILE: notesvc/controllers/__init__.py ===============

=============== FILE: notesvc/controllers/notes_controller_base.py ===============
# Generated from openapi.yaml. DO NOT EDIT.
from __future__ import annotations
from fastapi import APIRouter, Depends
from notesvc.dtos import CreateNoteRequest, NoteResponse
from notesvc.infrastructure.auth import AuthContext, get_auth_context


class BaseNotesController:
    def __init__(self) -> None:
        self.router = APIRouter(prefix="/notes", tags=["notes"])
        self.router.add_api_route(
            "", self.list_notes, methods=["GET"],
            response_model=list[NoteResponse],
        )
        self.router.add_api_route(
            "/{note_id}", self.get_note, methods=["GET"],
            response_model=NoteResponse,
        )
        self.router.add_api_route(
            "", self.create_note, methods=["POST"],
            response_model=NoteResponse, status_code=201,
        )
        self.router.add_api_route(
            "/{note_id}/archive", self.archive_note, methods=["POST"],
            response_model=NoteResponse,
        )

    async def list_notes(
        self, auth: AuthContext = Depends(get_auth_context),
    ) -> list[NoteResponse]:
        raise NotImplementedError

    async def get_note(
        self, note_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> NoteResponse:
        raise NotImplementedError

    async def create_note(
        self, body: CreateNoteRequest, auth: AuthContext = Depends(get_auth_context),
    ) -> NoteResponse:
        raise NotImplementedError

    async def archive_note(
        self, note_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> NoteResponse:
        raise NotImplementedError

=============== FILE: notesvc/domain/__init__.py ===============

=============== FILE: notesvc/domain/exceptions.py ===============
from __future__ import annotations


class DomainError(Exception):
    ...


class NotFoundError(DomainError):
    ...


class ForbiddenError(DomainError):
    ...

=============== FILE: notesvc/domain/models.py ===============
from __future__ import annotations
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, ConfigDict


class Note(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: str
    title: str
    body: str
    status: Literal["active", "archived"]
    author_id: str
    created_at: datetime

=============== FILE: notesvc/domain/services.py ===============
from __future__ import annotations
from datetime import datetime, timezone
from notesvc.domain.exceptions import ForbiddenError, NotFoundError
from notesvc.domain.models import Note
from notesvc.dtos import CreateNoteRequest


class NoteService:
    """In-memory stub. Authorization is enforced here, in the domain."""

    def __init__(self) -> None:
        self._store: dict[str, Note] = {}
        self._counter = 0

    async def list_for_user(self, user_id: str) -> list[Note]:
        return [n for n in self._store.values() if n.author_id == user_id]

    async def get(self, user_id: str, note_id: str) -> Note:
        note = self._store.get(note_id)
        if note is None:
            raise NotFoundError(f"Note {note_id} not found")
        if note.author_id != user_id:
            raise ForbiddenError(f"User {user_id} may not access note {note_id}")
        return note

    async def create(self, user_id: str, data: CreateNoteRequest) -> Note:
        self._counter += 1
        note = Note(
            id=str(self._counter), title=data.title, body=data.body,
            status="active", author_id=user_id,
            created_at=datetime.now(timezone.utc),
        )
        self._store[note.id] = note
        return note

    async def archive(self, user_id: str, note_id: str) -> Note:
        note = await self.get(user_id, note_id)  # raises NotFound/Forbidden
        archived = note.model_copy(update={"status": "archived"})
        self._store[note.id] = archived
        return archived

## Output Specification

Implement:

1. `notesvc/mappers/note_mapper.py` — a stateless mapper class with a
   classmethod converting a domain `Note` to a `NoteResponse` DTO.

2. `notesvc/controllers/notes_controller.py` — a `NotesController` subclass of
   the generated `BaseNotesController`. It takes the `NoteService` via its
   constructor, and implements all four handler methods as thin adapters.

3. `notesvc/exception_handlers.py` — `register_exception_handlers(app)` mapping
   `NotFoundError` → 404 and `ForbiddenError` → 403 (empty body), with logging.

4. `notesvc/app.py` — a `create_app()` factory that, **synchronously**,
   instantiates the `NoteService`, constructs the `NotesController` with it,
   mounts the controller's router, and registers the exception handlers.
   `NoteService` is a pure in-memory service with no pool or connection to open
   or close, so `create_app()` needs **no `lifespan` at all** — do not add one,
   and do not use `@app.on_event`. (Wiring is synchronous construction; a
   `lifespan` is only warranted when a container owns resources needing async
   teardown.)

Then write `tests/test_notes_controller.py` using FastAPI's `TestClient`:
inject a fake or real `NoteService`, override `get_auth_context` via
`app.dependency_overrides`, and assert that getting another user's note returns
403, a missing note returns 404, creating a note returns 201, and posting an
invalid body (empty title) returns 422.
</content>
