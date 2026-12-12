# Event Sourcing with .NET and EventStoreDB

A small reference application demonstrating the separation of event persistence from a PostgreSQL read model. The Todo domain is deliberately simple so the focus remains on event-driven architecture.

## Architecture

```mermaid
flowchart LR
  C[POST / PUT api/todo] --> E[EventStoreDB]
  E --> P[Background read-model projection]
  P --> D[(PostgreSQL)]
  Q[GET api/todo] --> D
```

- Writes append TodoCreatedEvent or TodoStatusUpdatedEvent to a per-item event stream.
- EventStore subscribes to events and deserialises them into known event types.
- ReadModelProjection processes events and persists the current item state through Entity Framework Core.
- Reads query PostgreSQL directly. Read-after-write consistency is therefore eventual, not guaranteed.

## Running locally

The existing project targets .NET 7 and references preview EF Core 8 packages. Treat this as a historical demonstration; upgrading to a supported, mutually compatible SDK and dependencies is a prerequisite for a maintained deployment.

Provide local EventStoreDB and PostgreSQL instances, then configure ConnectionStrings__Esdb and ConnectionStrings__Postgres through environment variables or local development secrets. Do not commit credentials.

From the repository root, use the compatible SDK required by global.json:

```sh
dotnet restore
dotnet build
```

Apply the existing EF Core migrations to the local PostgreSQL database with a compatible dotnet-ef tool. Then run the API in Development mode:

```sh
dotnet run --project EventSourcedTodoApp
```

Use the Swagger UI in Development or the /api/todo endpoint to explore GET, POST and PUT. Local startup has not been independently validated in this refresh.

## Architectural trade-offs

Event Sourcing preserves the sequence of state transitions, at the cost of projection lag, event-schema evolution and more complex recovery. It is not inherently preferable to ordinary CRUD for a small Todo application.

## Reliability roadmap

- Use expected stream revisions to enforce concurrency rules.
- Persist projection checkpoints and make replay idempotent.
- Define stable, versioned event identifiers rather than relying on CLR class names.
- Test duplicate delivery, restart recovery and concurrent writes.
- Upgrade dependencies and add reproducible integration infrastructure.

This repository demonstrates the core pattern; it does not yet provide production-grade guarantees or measured performance results.

## Projection hardening progress

The create-event projection now checks for an existing item before inserting, avoiding duplicate inserts during sequential replay. This is not a durable checkpoint or a concurrency-safe exactly-once guarantee. See [projection recovery design](docs/projection-recovery.md). Build and replay tests remain pending.
