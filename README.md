# MOFA Project

Initial architecture workspace for an emergency response automation system for Korean citizens abroad.

## Workspace Layout

- `apps/citizen-app`: Mobile app placeholder for the citizen-facing chatbot.
- `apps/console-web`: Web console placeholder for response staff.
- `services/main-api`: Java Spring Boot main API server.
- `services/ai-agent-server`: Python FastAPI server for LangGraph / multi-agent execution.
- `infra`: Local infrastructure, database scripts, Docker configuration.
- `notebooks`: Experimental notebooks for agent workflow research.
- `shared`: API contracts and shared schemas between services.
- `docs`: Architecture and implementation notes.

## Current E2E Demo

Temporary verification frontends are available:

- `apps/citizen-app`: minimal Expo/React Native citizen chatbot test app.
- `apps/console-web`: minimal React staff console test web.

See `docs/e2e-demo.md` for the full run order.
