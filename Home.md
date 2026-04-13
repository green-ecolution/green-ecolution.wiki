# Green Ecolution Wiki 🌿

**Green Ecolution** is a smart irrigation and green-space management platform. Soil-moisture sensors report LoRaWAN data via [The Things Network](https://www.thethingsnetwork.org/), the backend evaluates each tree's watering status, and an optimized watering route is generated for the maintenance fleet.

The project is developed in cooperation with [TBZ Flensburg](https://www.tbz-flensburg.de/) (Technisches Betriebszentrum Flensburg) and grew out of the Applied Computer Science master's program at [Hochschule Flensburg](https://hs-flensburg.de/en).

## Repositories

- Main monorepo: [`green-ecolution/green-ecolution`](https://github.com/green-ecolution/green-ecolution) — backend, frontend, deploy manifests, and infrastructure compose files.
- Demo instance: <https://demo.green-ecolution.de>
- Stage instance: <https://app.stage.green-ecolution.de>

## Documentation map

### Backend
- [[Overview|backend/Home]] · [[Tech Stack|backend/Tech-Stack]] · [[Structure|backend/Structure]]
- Architecture: [[General architecture|backend/General-architecture]] · [[Repositories|backend/Repositories]] · [[Event Handling & Messaging|backend/Event-Handling-&-Messaging]] · [[Scheduler|backend/Scheduler]] · [[Plugin System|backend/Plugin-System]]
- Data: [[Database Model|backend/Database-Model]] · [[Migrations|backend/Migrations]] · [[Seeding data|backend/Seeding-data]]
- Setup: [[Local Development|backend/Local-Development]] · [[Configuration|backend/Configuration]] · [[Demo Setup|backend/Demo-Setup]]
- IoT: [[What is TTN?|backend/What-is-TTN?]] · [[MQTT|backend/MQTT]] · [[Payload|backend/Payload]] · [[Data analysis|backend/Data-analysis]] · [[Data Evaluation|backend/Data-Evaluation]]
- Routing: [[Routing Logic|backend/Routing-Logic]] · [[Vroom|backend/Vroom]] · [[Valhalla|backend/Valhalla]] · [[OpenRouteService|backend/Openrouteservice]]
- Deployment: [[CI-CD Pipeline|backend/CI-CD-Pipeline]] · [[Containerization|backend/Containerization]]

### Frontend
- [[Overview|frontend/Home]] · [[Tech Stack|frontend/Tech-Stack]] · [[Workspaces|frontend/Workspaces]] · [[Dependencies|frontend/Dependencies]]
- Setup: [[Local Development|frontend/Local-Development]] · [[Backend Client|frontend/Backend-Client]] · [[Environment Variables|frontend/Environment-Variables]]
- UI: [[UI Package|frontend/UI-Package]] · [[Components|frontend/Components]] · [[Styling Strategy|frontend/Styling-Strategy]]
- PWA: [[PWA|frontend/PWA]]
- Deployment: [[CI-CD|frontend/CI-CD]] · [[Containerization|frontend/Containerization]]

### Deployment & Operations
- [[Kubernetes]] · [[Kustomize]] · [[CI-CD]] · [[How-to-release]]
