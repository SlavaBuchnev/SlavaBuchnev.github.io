---
title: cf-analysis
date: 2026-12-23
technologies: [Scala 3, ZIO, sbt, Docker, Prometheus, Grafana, Chart.js]
repo: https://github.com/SlavaBuchnev/cf-analysis
layout: page
description: |
    A Codeforces contest analytics service written in Scala 3 with ZIO.
    It downloads contest submissions via the Codeforces API, caches them
    with incremental updates and serves a REST JSON API, Prometheus metrics
    and an embedded SPA dashboard with tables and charts.
---

## What it does

`cf-analysis` analyzes submissions of a Codeforces contest and helps explore how participants and languages performed:

- **Contest data ingestion.** Downloads submissions through the official Codeforces API (signed requests with SHA-512 `apiSig`, `asManager=true`) with pagination and submission limits.
- **Caching with incremental updates.** Submissions are cached with a cache (`zio-cache` + `Ref`) supporting `refreshAfter` / `idleTtl` policies, warmup on startup and a background reaper evicting idle contests.
- **REST API.** Endpoints for contest summary, participant cards, and paginated/filterable submission lists (by handle, verdict, language, problem).
- **Built-in SPA.** A lightweight frontend (vanilla JS + Chart.js, no bundler) with contest overviews, participant drill-down pages and per-language / per-problem views.
- **Observability.** Prometheus gauge metrics (`cf_user_*`) by handle, problem and language, exposed on `/metrics`; structured JSON logs with `requestId` propagation; Docker Compose setup for local Prometheus + Grafana dashboards.

## Reliability & engineering highlights

- **Resilience to upstream failures:** rate limiting, retries with backoff and circuit breakers (`rezilience`) around Codeforces API calls; typed domain errors instead of bare exceptions.
- **Modern JVM stack:** Scala 3, ZIO 2 (`zio-http`), sbt 2, JDK 25 with ZGC; runs as a non-root user in a container with container-aware memory limits.
- **Testing:** unit and HTTP route tests on `zio-test` + `scalamock-zio` (external API mocked, time tested with `TestClock`).
- **CI/CD:** GitHub Actions run tests and scalafmt checks, build Docker images and publish them to Docker Hub and GHCR; deployment to Render is triggered via a workflow.

## Links

- **Repository:** [github.com/SlavaBuchnev/cf-analysis](https://github.com/SlavaBuchnev/cf-analysis)
- **Docker image:** `ghcr.io/slavabuchnev/cf-analysis:latest`
- **Live demo:** [cf-analysis.up.railway.app](https://cf-analysis.up.railway.app/)
