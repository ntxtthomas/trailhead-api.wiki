# Backend Architecture — Rails API

### Responsibilities:
- Data fetching from external APIs
- Persistence (Postgres + PostGIS)
- Authentication (JWT)
- JSON serialization
- Exposing API endpoints to the frontend

### Key Components
- Models (Park, RecreationArea, User)
- Service objects for NPS/RIDB sync
- Serializers for API output
- Controllers for REST resources
- Jobs for sync tasks
