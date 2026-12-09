# Trident

Trident applies attribute-based access control (ABAC) to AI agents. Its Python runtime enforces policies across filesystem, network, and PostgreSQL access, with authorization checks for tool calls. As control passes between agents, the runtime applies the active agent's policies.

## Repositories

| Repository | Contents |
| --- | --- |
| [abac](https://github.com/tridentfsnetdb-max/abac) | Python runtime, agent identity management, and resource enforcement. |
| [cedar-agent](https://github.com/tridentfsnetdb-max/cedar-agent) | Policy service that stores policies, entities, and schemas and evaluates requests using Cedar. |
| [postgres-cedar-auth](https://github.com/tridentfsnetdb-max/postgres-cedar-auth) | Patched PostgreSQL and the authorization extension that uses the active agent's identity. |
| [experiments](https://github.com/tridentfsnetdb-max/experiments) | Authorization demonstrations, a library example, and latency benchmarks. |

## Getting started

Clone or download all four repositories into the same parent directory, using the folder names listed above. From that directory, follow the [experiments README](https://github.com/tridentfsnetdb-max/experiments/blob/main/README.md) to install the dependencies and run the experiments.
