# Domain architecture

The recommended domain architecture is a modular monolith with explicit context modules:

```text
Catalog | Authoring | Progress | Goals | Access | Credentialing | Administration
                         ↓
                 Shared FastAPI runtime
                         ↓
                    PostgreSQL
```

Boundaries should be enforced first in code ownership and interfaces. Microservices are
not a consequence of bounded contexts; deployment separation requires independent scaling,
team ownership, compliance, or failure-isolation evidence.
