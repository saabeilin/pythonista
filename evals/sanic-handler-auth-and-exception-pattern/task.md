# Document Sharing API Blueprint

## Problem/Feature Description

A document management SaaS is building its internal file-sharing service using Sanic. The service has a simple concept: users can upload documents (represented as metadata records — no actual file storage needed for this task), list their own documents, retrieve a specific document, and delete a document they own.

The domain logic is already implemented. The task is to wire it into a Sanic blueprint following the team's architecture. The blueprint should expose four endpoints:

- `GET /documents/` — list all documents belonging to the authenticated user
- `GET /documents/{id_}/` — retrieve a single document (only if owned by the caller)
- `POST /documents/` — create a document record
- `DELETE /documents/{id_}/` — delete a document (only if owned by the caller)

The service already has a stub `get_auth_context`, `handle_service_exceptions`, and a domain service with the appropriate methods. Engineers must write the blueprint implementation and app wiring.

## Input Files

The following stub files define the existing infrastructure. Extract them before beginning.

=============== FILE: docservice/__init__.py ===============

=============== FILE: docservice/domain/__init__.py ===============

=============== FILE: docservice/domain/models.py ===============
from __future__ import annotations
from pydantic import BaseModel, Field, ConfigDict


class Document(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: str
    owner_id: str
    title: str
    content_type: str
    size_bytes: int = Field(ge=0)


class CreateDocumentRequest(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    content_type: str
    size_bytes: int = Field(ge=0)

=============== FILE: docservice/infrastructure/__init__.py ===============

=============== FILE: docservice/infrastructure/auth.py ===============
from __future__ import annotations
from dataclasses import dataclass
import sanic


@dataclass(frozen=True)
class AuthContext:
    user_id: str
    scopes: list[str]


def get_auth_context(request: sanic.Request) -> AuthContext:
    """Extract auth context from request. Raises 403 if token missing/invalid."""
    token = request.headers.get("Authorization", "")
    if not token.startswith("Bearer "):
        import sanic.exceptions
        raise sanic.exceptions.Forbidden("Missing auth token")
    # In production this would validate the JWT; for this stub, extract user_id from token
    user_id = token.replace("Bearer ", "").split(":")[0]
    return AuthContext(user_id=user_id, scopes=["read", "write"])

=============== FILE: docservice/infrastructure/exceptions.py ===============
from __future__ import annotations
import contextlib
import logging
import sanic
import sanic.response
from typing import AsyncGenerator


@contextlib.asynccontextmanager
async def handle_service_exceptions(logger: logging.Logger) -> AsyncGenerator[None, None]:
    """Catch domain exceptions and convert to HTTP responses."""
    try:
        yield
    except ValueError as exc:
        logger.warning("Service raised ValueError: %s", exc)
        raise sanic.exceptions.NotFound(str(exc)) from exc
    except PermissionError as exc:
        logger.warning("Permission denied: %s", exc)
        raise sanic.exceptions.Forbidden(str(exc)) from exc

=============== FILE: docservice/domain/services.py ===============
from __future__ import annotations
from docservice.domain.models import Document, CreateDocumentRequest
from docservice.infrastructure.auth import AuthContext


class DocumentService:
    """Stub implementation — stores documents in memory."""

    def __init__(self) -> None:
        self._store: dict[str, Document] = {}
        self._counter = 0

    async def list_for_user(self, auth_context: AuthContext) -> list[Document]:
        return [d for d in self._store.values() if d.owner_id == auth_context.user_id]

    async def get(self, auth_context: AuthContext, doc_id: str) -> Document | None:
        return self._store.get(doc_id)

    async def create(self, auth_context: AuthContext, data: CreateDocumentRequest) -> Document:
        self._counter += 1
        doc = Document(
            id=str(self._counter),
            owner_id=auth_context.user_id,
            title=data.title,
            content_type=data.content_type,
            size_bytes=data.size_bytes,
        )
        self._store[doc.id] = doc
        return doc

    async def delete(self, auth_context: AuthContext, doc_id: str) -> None:
        if doc_id not in self._store:
            raise ValueError(f"Document {doc_id} not found")
        if self._store[doc_id].owner_id != auth_context.user_id:
            raise PermissionError(f"Not authorised to delete document {doc_id}")
        del self._store[doc_id]

## Output Specification

Implement the following files:

1. `docservice/schemas.py` — Pydantic presentation schemas for API responses (DocumentResponse, etc.)
2. `docservice/mappers/document_mapper.py` — mapper from domain Document to presentation schema
3. `docservice/blueprints/documents_blueprint.py` — base blueprint (can be a simple Sanic Blueprint subclass with route registration)
4. `docservice/blueprints/documents_api.py` — the handler implementation class
5. `docservice/app.py` — Sanic app factory with proper service wiring

The service should be runnable. Write a short `run.py` that creates and starts the app.
