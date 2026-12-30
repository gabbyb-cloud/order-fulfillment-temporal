# Order Fulfillment Service

A backend workflow lab exploring how orders recover when payments, inventory or other steps fail.

[Try the browser simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/order-fulfillment.html?mode=try) · [Design](DESIGN.md) · [Engineering reference](ENGINEERING_REFERENCE.md)

## What it demonstrates

- Durable Temporal workflows, bounded retries and safe cancellation.
- Compensation for partially completed workflows.
- Failure classification and recovery after worker restarts.

## Engineering evidence

Documented local results: **11 automated tests passed** and **25/25 authenticated benchmark submissions succeeded**. Average submission latency was 38.74 ms (p95 75.51 ms) on the local Docker Compose stack. Submission latency is not complete workflow duration or a production benchmark.

**Stack:** Python · FastAPI · Temporal · PostgreSQL · Docker.

## Run locally

With Docker and Git, copy `.env.example` to `.env`, then run `docker compose up --build -d`. See [complete setup](ENGINEERING_REFERENCE.md#quick-start).

## Scope

Payment, inventory and shipping activities are simulated. The browser experience does not execute live services. Local API-key authentication and operational events are not production identity or observability controls. See [tradeoffs and evidence](ENGINEERING_REFERENCE.md). Existing repository license terms remain unchanged.
