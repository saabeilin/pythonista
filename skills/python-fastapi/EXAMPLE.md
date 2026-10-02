# Complete FastAPI Example

A worked tasks service showing the full contract-first flow: spec → generated
DTOs → generated controller base → engineer implementation → composition root →
tests. It exercises every seam this skill cares about.

---

## `openapi.yaml` (excerpt — source of truth)

```yaml
openapi: "3.0.3"
info:
  title: Tasks API
  version: "1.0.0"

paths:
  /tasks:
    get:
      operationId: listTasks
      responses:
        "200":
          content:
            application/json:
              schema:
                type: array
                items: { $ref: "#/components/schemas/TaskResponse" }
    post:
      operationId: createTask
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/CreateTaskRequest" }
      responses:
        "201":
          content:
            application/json:
              schema: { $ref: "#/components/schemas/TaskResponse" }

  /tasks/{task_id}/complete:
    post:
      operationId: completeTask
      parameters:
        - { name: task_id, in: path, required: true, schema: { type: string } }
      responses:
        "200":
          content:
            application/json:
              schema: { $ref: "#/components/schemas/TaskResponse" }
        "403": { description: Not the assignee }
        "404": { description: Task not found }

components:
  schemas:
    CreateTaskRequest:
      type: object
      required: [title]
      properties:
        title: { type: string, minLength: 1, maxLength: 200 }
    TaskResponse:
      type: object
      required: [id, title, status, assigned_to, created_at]
      properties:
        id: { type: string }
        title: { type: string }
        status: { type: string, enum: [open, in_progress, completed, cancelled] }
        assigned_to: { type: string }
        created_at: { type: string, format: date-time }
```

---

## `dtos.py` (generated — do not edit)

```python
# Generated from openapi.yaml. DO NOT EDIT.
from __future__ import annotations
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, Field


class CreateTaskRequest(BaseModel):
    title: str = Field(min_length=1, max_length=200)


class TaskResponse(BaseModel):
    id: str
    title: str
    status: Literal["open", "in_progress", "completed", "cancelled"]
    assigned_to: str
    created_at: datetime
```

---

## `controllers/tasks_controller_base.py` (generated — do not edit)

```python
# Generated from openapi.yaml. DO NOT EDIT.
from fastapi import APIRouter, Depends
from myservice.dtos import CreateTaskRequest, TaskResponse
from myservice.infrastructure.auth import AuthContext, get_auth_context


class BaseTasksController:
    def __init__(self) -> None:
        self.router = APIRouter(prefix="/tasks", tags=["tasks"])
        self.router.add_api_route(
            "", self.list_tasks, methods=["GET"],
            response_model=list[TaskResponse],
        )
        self.router.add_api_route(
            "", self.create_task, methods=["POST"],
            response_model=TaskResponse, status_code=201,
        )
        self.router.add_api_route(
            "/{task_id}/complete", self.complete_task, methods=["POST"],
            response_model=TaskResponse,
        )

    async def list_tasks(
        self, auth: AuthContext = Depends(get_auth_context),
    ) -> list[TaskResponse]:
        raise NotImplementedError

    async def create_task(
        self, body: CreateTaskRequest, auth: AuthContext = Depends(get_auth_context),
    ) -> TaskResponse:
        raise NotImplementedError

    async def complete_task(
        self, task_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> TaskResponse:
        raise NotImplementedError
```

---

## `domain/models.py`

```python
from __future__ import annotations
from datetime import datetime
from typing import Literal
from pydantic import BaseModel, ConfigDict

TaskStatus = Literal["open", "in_progress", "completed", "cancelled"]


class Task(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: str
    title: str
    status: TaskStatus
    assigned_to: str
    created_at: datetime
```

---

## `domain/exceptions.py`

```python
class DomainError(Exception):
    ...


class NotFoundError(DomainError):
    ...


class ForbiddenError(DomainError):
    ...
```

---

## `domain/services.py`

```python
from datetime import datetime, timezone
from myservice.domain.exceptions import ForbiddenError, NotFoundError
from myservice.domain.models import Task
from myservice.dtos import CreateTaskRequest


class TaskService:
    def __init__(self, repo) -> None:
        self._repo = repo

    async def list_for_user(self, user_id: str) -> list[Task]:
        return await self._repo.list_for_assignee(user_id)

    async def create(self, user_id: str, data: CreateTaskRequest) -> Task:
        task = Task(
            id=await self._repo.next_id(),
            title=data.title,
            status="open",
            assigned_to=user_id,
            created_at=datetime.now(timezone.utc),
        )
        await self._repo.save(task)
        return task

    async def complete(self, user_id: str, task_id: str) -> Task:
        task = await self._repo.find(task_id)
        if task is None:
            raise NotFoundError(f"Task {task_id} not found")
        if task.assigned_to != user_id:        # authorization lives here
            raise ForbiddenError(f"User {user_id} is not the assignee of {task_id}")
        completed = task.model_copy(update={"status": "completed"})
        await self._repo.save(completed)
        return completed
```

---

## `mappers/task_mapper.py`

```python
from myservice.domain.models import Task
from myservice.dtos import TaskResponse


class TaskMapper:
    @classmethod
    def to_dto(cls, task: Task) -> TaskResponse:
        return TaskResponse(
            id=task.id,
            title=task.title,
            status=task.status,
            assigned_to=task.assigned_to,
            created_at=task.created_at,
        )
```

---

## `controllers/tasks_controller.py` (engineer implements this)

```python
import logging
from fastapi import Depends
from myservice.controllers.tasks_controller_base import BaseTasksController
from myservice.domain.services import TaskService
from myservice.dtos import CreateTaskRequest, TaskResponse
from myservice.infrastructure.auth import AuthContext, get_auth_context
from myservice.mappers.task_mapper import TaskMapper

logger = logging.getLogger(__name__)


class TasksController(BaseTasksController):
    def __init__(self, task_service: TaskService) -> None:
        super().__init__()
        self._task_service = task_service

    async def list_tasks(
        self, auth: AuthContext = Depends(get_auth_context),
    ) -> list[TaskResponse]:
        tasks = await self._task_service.list_for_user(auth.user_id)
        return [TaskMapper.to_dto(t) for t in tasks]

    async def create_task(
        self, body: CreateTaskRequest, auth: AuthContext = Depends(get_auth_context),
    ) -> TaskResponse:
        task = await self._task_service.create(auth.user_id, body)
        return TaskMapper.to_dto(task)

    async def complete_task(
        self, task_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> TaskResponse:
        task = await self._task_service.complete(auth.user_id, task_id)
        return TaskMapper.to_dto(task)
```

Every method is receive → delegate → map. The 404 and 403 for `complete_task`
are produced by the domain raising, mapped by the exception handlers — the
controller names neither status.

---

## `exception_handlers.py`

```python
import logging
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from myservice.domain.exceptions import ForbiddenError, NotFoundError

logger = logging.getLogger(__name__)


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(NotFoundError)
    async def _not_found(request: Request, exc: NotFoundError) -> JSONResponse:
        logger.info("Not found: %s", exc)
        return JSONResponse(status_code=404, content={"error": str(exc)})

    @app.exception_handler(ForbiddenError)
    async def _forbidden(request: Request, exc: ForbiddenError) -> JSONResponse:
        logger.warning("Forbidden: %s", exc)
        return JSONResponse(status_code=403, content={})
```

---

## `composition.py`

```python
from myservice.config import Settings
from myservice.domain.services import TaskService
from myservice.infrastructure.db import create_engine  # sync, lazy-connecting
from myservice.infrastructure.db.repositories import PostgresTaskRepository


class Container:
    def __init__(self, settings: Settings) -> None:
        self._engine = create_engine(settings.database_url)   # constructed, not connected
        self.task_service = TaskService(PostgresTaskRepository(self._engine))

    async def aclose(self) -> None:
        await self._engine.dispose()


def build_container(settings: Settings) -> Container:
    return Container(settings)
```

---

## `app.py`

```python
import contextlib
from fastapi import FastAPI
from myservice.composition import Container, build_container
from myservice.config import Settings
from myservice.controllers.tasks_controller import TasksController
from myservice.exception_handlers import register_exception_handlers


def _resource_lifespan(container: Container):
    @contextlib.asynccontextmanager
    async def lifespan(app: FastAPI):
        yield
        await container.aclose()      # teardown only; present because we own an engine
    return lifespan


def create_app(settings: Settings | None = None) -> FastAPI:
    settings = settings or Settings()
    container = build_container(settings)             # synchronous wiring

    app = FastAPI(title="tasks", lifespan=_resource_lifespan(container))
    app.state.container = container
    register_exception_handlers(app)

    app.include_router(TasksController(container.task_service).router)

    @app.get("/health", tags=["ops"])
    async def health() -> dict[str, str]:
        return {"status": "ok"}

    return app


app = create_app()   # uvicorn myservice.app:app
```

---

## `tests/workflow/test_tasks_controller.py`

```python
from datetime import datetime, timezone
import pytest
from fastapi import FastAPI
from fastapi.testclient import TestClient
from myservice.controllers.tasks_controller import TasksController
from myservice.domain.models import Task
from myservice.exception_handlers import register_exception_handlers
from myservice.infrastructure.auth import AuthContext, get_auth_context
from tests.fakes.services import FakeTaskService

TEST_AUTH = AuthContext(user_id="user-99", scopes=["read", "write"])


def make_task(task_id="t-1", assigned_to="user-99", status="open") -> Task:
    return Task(
        id=task_id, title="Test", status=status,
        assigned_to=assigned_to, created_at=datetime(2025, 1, 1, tzinfo=timezone.utc),
    )


@pytest.fixture
def fake_service() -> FakeTaskService:
    return FakeTaskService()


@pytest.fixture
def client(fake_service: FakeTaskService) -> TestClient:
    app = FastAPI()
    register_exception_handlers(app)
    app.include_router(TasksController(fake_service).router)
    app.dependency_overrides[get_auth_context] = lambda: TEST_AUTH
    return TestClient(app)


def test_list_returns_only_callers_tasks(client, fake_service):
    fake_service.seed(make_task("t-1", assigned_to="user-99"))
    fake_service.seed(make_task("t-2", assigned_to="other"))
    resp = client.get("/tasks")
    assert resp.status_code == 200
    assert [t["id"] for t in resp.json()] == ["t-1"]


def test_complete_others_task_is_403(client, fake_service):
    fake_service.seed(make_task("t-1", assigned_to="someone-else"))
    resp = client.post("/tasks/t-1/complete")
    assert resp.status_code == 403


def test_complete_missing_task_is_404(client):
    resp = client.post("/tasks/nope/complete")
    assert resp.status_code == 404


def test_create_returns_201(client):
    resp = client.post("/tasks", json={"title": "Write the spec"})
    assert resp.status_code == 201
    assert resp.json()["status"] == "open"


def test_create_rejects_empty_title(client):
    resp = client.post("/tasks", json={"title": ""})
    assert resp.status_code == 422
```
</content>
