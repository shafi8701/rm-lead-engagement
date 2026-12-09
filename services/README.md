# services

Business-logic services. Each subfolder is a separate, independently deployable application:
- runs in its own Docker container on its own server group
- does one business job
- talks to other services only through the message bus or defined APIs
- can be built, tested, released and scaled on its own

Supporting services (analytics, logging, audit, evaluation) live in `platform-services/`.

Each service folder will contain:
```
src/          service code
tests/        unit tests
Dockerfile    container definition
README.md     purpose, inputs, outputs, how to run
```

Flow: lead-intake -> consent-gate -> (scoring + recommendation in parallel) -> allocation -> whatsapp-engagement.
