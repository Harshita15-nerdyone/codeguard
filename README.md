# CodeGuard

AI-powered code review microservices platform built with Spring Boot, Kafka, and Next.js.

## Architecture

- `codeguard-backend/` — Gradle multi-module Spring Boot microservices
  - `webhook-service` — receives GitHub PR webhooks
  - `review-service` — runs AI code review via Claude/GPT-4
  - `notification-service` — posts review comments back to GitHub
  - `config-service` — manages per-repo review rules
  - `shared-lib` — common DTOs, events, and config
- `codeguard-web/` — Next.js 14 dashboard (separate repo, coming soon)

## Tech stack

Java 21, Spring Boot 3, Spring Cloud Gateway, Kafka, Redis, PostgreSQL, Docker, LangChain4j

## Status

Work in progress.
