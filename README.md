# Bracket Hub

A web platform for organizing gaming tournaments: teams, registrations, automatic bracket generation, match results and rankings.

> **Status:** under active development (Phase 1: foundation).

## Features (planned)

- Player accounts with JWT authentication and roles (player, organizer, admin)
- Teams, invitations and team management
- Tournament creation with registration rules, deadlines and participant limits
- Automatic bracket generation (single elimination, later double elimination and round-robin)
- Match result reporting with confirmation from both sides and dispute resolution
- Leaderboards and an ELO rating system
- Notifications and scheduled background jobs
- Live bracket updates via WebSockets
- React frontend with a clean, esports-inspired design

## Tech stack

- **Backend:** Python, Django, Django REST Framework, PostgreSQL
- **Background jobs and caching:** Celery, Redis
- **Frontend:** React (Vite), Bootstrap
- **DevOps:** Docker, GitHub Actions

## Project structure

```
bracket-hub/
  backend/    Django REST API
  frontend/   React application
```

## Roadmap

- [ ] **Phase 1:** Project setup, PostgreSQL, custom user model, JWT authentication, profiles and roles
- [ ] **Phase 2:** Teams, games and tournaments, registrations and validation rules
- [ ] **Phase 3:** Bracket generation, matches and result reporting
- [ ] **Phase 4:** Rankings and ELO, filtering, pagination, query optimization
- [ ] **Phase 5:** Celery and Redis, scheduled jobs, caching
- [ ] **Phase 6:** Real-time updates with Django Channels
- [ ] **Phase 7:** Tests, Docker, CI/CD, API documentation and deployment

The React frontend is built alongside the backend, one small slice after each phase.

## Getting started

Setup instructions will be added as the project grows.