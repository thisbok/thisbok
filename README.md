# Hi, I'm thisbok 👋

Backend developer with 8+ years of experience, most recently building digital asset exchange systems. I care about understanding how money and regulation actually flow through a service before writing the code for it — and I run AI coding agents inside the team's delivery pipeline.

## Domain knowledge

- **Digital asset exchange** — deposit/withdrawal flows, custody wallet operations (Fireblocks), multi-network support, trade and chart data
- **Compliance** — AML monitoring, Travel Rule, identity verification and 2FA, ISMS audits
- **High-trust system design** — data consistency, idempotency, failure recovery, access control, encryption, audit trails

## Working with AI

I run AI coding agents through the same delivery pipeline as human developers, and rolled this workflow out across my team.

- **Jira, Confluence** — connected over MCP, so the agent reads the ticket's requirements, design docs, and domain rules directly
- **GitLab** — the agent works on a branch and opens the merge request itself; a human reviews it
- **Integration tests, Jenkins** — a change has to pass the integration-test environment before Jenkins builds it
- **Beyond feature work** — legacy code analysis and refactoring, incident log analysis, documentation

In systems that move money, agent output is never trusted by default. [agent-integration-gate](https://github.com/thisbok/agent-integration-gate) is how I gate it.

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Java, Rust, Python, TypeScript |
| Backend | Spring, Spring Boot |
| Data | MySQL, Redis, Elasticsearch |
| Messaging | Kafka, RabbitMQ |
| Infra | Docker, Kubernetes, Jenkins, Argo CD, AWS |
| Observability | Prometheus, Loki, Kibana |

## Other projects

| Project | Description |
| --- | --- |
| [spring-cloud-gateway-security-example](https://github.com/thisbok/spring-cloud-gateway-security-example) | Spring Cloud Gateway Open API example with Docker infra settings |
| [blockchain-wallet-sign-verify](https://github.com/thisbok/blockchain-wallet-sign-verify) | Blockchain wallet sign & verify |
| [isms-for-mac](https://github.com/thisbok/isms-for-mac) | ISMS checks for macOS |
