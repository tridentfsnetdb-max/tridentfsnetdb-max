# Trident

Attribute-based access control for collaborative AI agents

---

Trident enforces agent-specific policies across filesystem, network, and PostgreSQL access, with additional authorization checks for tool calls. A shared Python runtime applies each active agent's policies as control passes between agents. [Cedar-Agent](https://github.com/tridentfsnetdb-max/cedar-agent) stores policies, entities, and schemas and evaluates authorization requests using Cedar.

## Repositories

| Repository | Description |
| --- | --- |
| [abac](https://github.com/tridentfsnetdb-max/abac) | Python runtime, agent identity management, and resource enforcement. |
| [cedar-agent](https://github.com/tridentfsnetdb-max/cedar-agent) | Policy service that stores policies, entities, and schemas and evaluates requests using Cedar. |
| [postgres-cedar-auth](https://github.com/tridentfsnetdb-max/postgres-cedar-auth) | Patched PostgreSQL and the authorization extension that uses the active agent's identity. |
| [experiments](https://github.com/tridentfsnetdb-max/experiments) | Authorization demonstrations, a library example, and latency benchmarks. |

## Quick Start

Clone the four repositories as sibling directories on a Linux host with Bubblewrap and access to `/dev/fuse`. Follow the [installation guide](https://github.com/tridentfsnetdb-max/experiments#installation) for system dependencies and the Cedar-Agent and PostgreSQL builds.

From the parent directory, set up Python and run the [deterministic authorization demo](https://github.com/tridentfsnetdb-max/experiments/tree/main/authorization_demo).

```bash
python3 -m venv .venv
.venv/bin/python -m pip install langchain langgraph fusepy 'psycopg[binary]>=3,<4' 'sqlalchemy>=2,<3'
export ABAC_TEST_CEDAR_BINARY="$PWD/cedar-agent/target/release/cedar-agent"
export ABAC_TEST_POSTGRES_BIN="$PWD/.local/pg-install/bin"
.venv/bin/python experiments/authorization_demo/run.py
```

The demo starts its own services and checks two agents with different permissions. It requires no model API key.

## Architecture Overview

```mermaid
flowchart LR
    Agents[Collaborating agents] --> Runtime[Shared ABAC runtime]
    Runtime --> Filesystem[FUSE filesystem]
    Runtime --> Network[Network proxy]
    Runtime --> Database[Patched PostgreSQL]
    Runtime --> Tools[Tool callbacks]
    Filesystem --> Cedar[Cedar-Agent]
    Network --> Cedar
    Database -->|ACL fallback| Cedar
    Tools -->|Configured checks| Cedar
```

Trident uses [ARCADE](https://github.com/archarcade)'s PostgreSQL authorization hooks and adds integration with the active agent's identity.

## Licenses

See the [Cedar-Agent license](https://github.com/tridentfsnetdb-max/cedar-agent/blob/main/LICENSE) and the [PostgreSQL copyright and license notice](https://github.com/tridentfsnetdb-max/postgres-cedar-auth/blob/main/COPYRIGHT).
