---
layout: post
title: "cf-analysis: building a Codeforces contest analytics service"
date: 2026-12-23 12:00:00 +0300
categories: blog
---

I recently built [cf-analysis](https://github.com/SlavaBuchnev/cf-analysis) — a small backend service that collects contest submissions from Codeforces and turns them into summaries, participant cards and metrics.

## Why

Codeforces API gives you raw submission lists, but answering questions like "which problems did participants fail most on?" or "what languages are used in this contest?" requires fetching pages of submissions and aggregating them yourself. I wanted a self-contained service that does this once and then serves results fast from a cache.

## How it works

- The service fetches contest submissions through the Codeforces API (requests signed with SHA-512, paginated by 1000 items).
- Data is kept in an in-memory cache with TTL and idle-expiration, plus a background job that evicts inactive contests.
- On top of the cache it serves a JSON API, Prometheus metrics (`cf_user_*`) and a simple SPA built with vanilla JS and Chart.js.

## What I focused on

The most interesting part for me was reliability around an external API: rate limiting, retries with backoff and circuit breakers, distinguishing transient network failures from domain errors like "contest not found". I also added structured JSON logging with request IDs and a Grafana dashboard so you can actually watch the service working.

The project is written in Scala 3 with ZIO and ships as a Docker image, so you can run it with a single `docker run` command.
