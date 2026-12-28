<p align="center">
  <img alt="Flenoq — Open-source email platform · Self-hosted · Multi-tenant" src="https://raw.githubusercontent.com/Flenoq/.github/main/profile/assets/social-preview.svg" width="100%">
</p>

<h1 align="center">Open-source email infrastructure, on your terms</h1>

<p align="center">
  A self-hostable, multi-tenant platform for transactional email, campaigns,
  and automated email workflows.
</p>

<p align="center">
  <a href="https://github.com/Flenoq/flenoq-docs/tree/main/docs-en">Documentation</a> ·
  <a href="https://github.com/Flenoq/flenoq-server#ver-flenoq-en-funcionamiento-docker-compose-local">Local setup</a> ·
  <a href="https://github.com/Flenoq/flenoq-helm">Helm charts</a> ·
  <a href="https://github.com/Flenoq/flenoq-server/issues">Issues</a>
</p>

---

## What is Flenoq?

Flenoq brings email operations into one platform for applications and teams.
Send transactional messages through an API, manage audiences and campaigns,
and build workflows from the web console or CLI. Connect your own delivery
providers instead of operating a mail server inside Flenoq.

Self-host the platform and keep control of your deployment and data. The
self-hosted product has no commercial usage quotas.

## Explore the platform

| Area | What you can do |
| --- | --- |
| Transactional email | Define reusable notifications, send through the API, and inspect message history. |
| Content | Create and version MJML templates and reusable blocks. |
| Audience | Manage contacts, consent lists, and segments. |
| Campaigns & automation | Schedule campaigns and coordinate workflows from triggers. |
| Multi-tenancy | Organize work into tenants and isolated workspaces with scoped permissions. |
| Delivery & operations | Configure providers and inspect delivery events and operational history. |

## Get started

### Run locally

For development, clone the server and dashboard **side by side**. You will
need Docker Compose, Python 3, OpenSSL, and curl.

```sh
git clone https://github.com/Flenoq/flenoq-server.git
git clone https://github.com/Flenoq/flenoq-dashboard.git
cd flenoq-server
./ops/dev/up.sh
```

Open `https://flenoq.localhost:8443`. Follow the server's
[local setup guide](https://github.com/Flenoq/flenoq-server#ver-flenoq-en-funcionamiento-docker-compose-local)
for first-time bootstrap, local TLS trust, and the optional demo. This Compose
setup is for development, not production.

### Self-host with Kubernetes

Start with the [Helm chart](https://github.com/Flenoq/flenoq-helm) and
[installation guide](https://github.com/Flenoq/flenoq-docs/blob/main/docs-en/installation.md).
Prepare PostgreSQL, HTTPS, and your secret management before deploying.

## Choose your interface

- **[Web console](https://github.com/Flenoq/flenoq-docs/tree/main/docs-en/console)** — manage tenants, content, audiences, and sends in the browser.
- **[HTTP API](https://github.com/Flenoq/flenoq-server/blob/main/api/openapi.yaml)** — integrate with the OpenAPI contract.
- **[CLI](https://github.com/Flenoq/flenoq-cli)** — work from the terminal or automate with JSON output.
- **[MCP](https://github.com/Flenoq/flenoq-docs/blob/main/docs-en/mcp.md)** — connect an AI client to Flenoq with scoped authorization.

For a guided workflow, see [Send your first email](https://github.com/Flenoq/flenoq-docs/blob/main/docs-en/guides/first-email.md).

## Repositories

| Repository | Purpose |
| --- | --- |
| [flenoq-server](https://github.com/Flenoq/flenoq-server) | Go backend, API, worker, migrations, and OpenAPI |
| [flenoq-dashboard](https://github.com/Flenoq/flenoq-dashboard) | React and TypeScript web console |
| [flenoq-cli](https://github.com/Flenoq/flenoq-cli) | Standalone command-line client |
| [flenoq-helm](https://github.com/Flenoq/flenoq-helm) | Kubernetes deployment charts |
| [flenoq-docs](https://github.com/Flenoq/flenoq-docs) | English and Spanish documentation |
| [flenoq-mcp](https://github.com/Flenoq/flenoq-mcp) | MCP integration overview |

The API and worker are modes of the same modular backend. PostgreSQL holds
the system database and a separate database per workspace.

## Contribute

Found a bug? [Open an issue](https://github.com/Flenoq/flenoq-server/issues)
or use the relevant repository's issue tracker.

For questions, ideas, and community conversations, join
[Flenoq Discussions](https://github.com/orgs/Flenoq/discussions).

For code contributions, read the repository's development instructions and the
[contribution guide](https://github.com/Flenoq/flenoq-docs/blob/main/docs-en/contributing.md).
Include tests for behavior and authorization changes.

For security guidance, see the [security documentation](https://github.com/Flenoq/flenoq-docs/blob/main/docs-en/security.md).
Never include credentials or customer data in public issues.
