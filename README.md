# iconys.bg

Engineering intelligence for high-trust teams.

We build self-hosted products for engineering knowledge, business operations, and AI-assisted software delivery.

- Website: https://iconys.bg
- Contact: iconys@iconys.bg

## Public work

### Iconys Knowledge Engine

Open-source CAD-first enterprise RAG with hybrid retrieval, graph-aware reasoning, project memory, and tenant isolation.

- GitHub: https://github.com/iconys-bg/iconys-knowledge-engine
- Docker Hub: https://hub.docker.com/r/iconys/iconys-knowledge-engine
- Product page: https://iconys.bg/products/knowledge-engine/
- Latest release: https://github.com/iconys-bg/iconys-knowledge-engine/releases/tag/v0.1.0

## 10-minute self-hosted quickstart

```bash
git clone https://github.com/iconys-bg/iconys-knowledge-engine.git
cd iconys-knowledge-engine
cp .env.example .env
docker compose up -d
```

Then run the service:

```bash
cargo run
curl http://localhost:3030/v1/health
```

## Focus

- CAD-first knowledge systems
- Self-hosted enterprise RAG
- Evidence-first retrieval and memory
- Practical AI infrastructure for real teams
