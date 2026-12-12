# Vaurd

**Define correct. Vaurd does the rest.**

[Website](https://vaurd.com) · [Docs](https://vaurd.com/docs/) · [Sign in](https://app.vaurd.com) · [Contact us](https://vaurd.com/contact-us/) · [LinkedIn](https://www.linkedin.com/company/vaurd-labs/)

Vaurd is a low-code, agent-based platform for validating business rules against your data systems at runtime. You describe what should happen when an order is placed, a payment arrives or a case is opened. Vaurd checks it across your systems as it happens, and acts when a rule is not met.

This organization is the home of the Vaurd platform, the Vaurd agent and the tooling to deploy it. Vaurd is built in Bengaluru, India by Vaurd Labs.

## How it works

1. **Event**: something happens in your business, and your system sends it to the agent.
2. **Fetch**: the agent reads the data it needs from your source systems.
3. **Rule**: the agent evaluates your condition and branches on the result.
4. **Action**: Vaurd sends an email or Slack message, or calls an API.

You connect these steps visually into a [flow](https://vaurd.com/docs/flows/), then publish it to one or more agents.

Vaurd has two parts:

| Part | Where it runs | What it does |
| --- | --- | --- |
| **Platform** | Hosted by Vaurd | Web application for configuring sources, events, flows and actions, and for registering and monitoring agents |
| **Agent** | Your own environment | Receives events, runs flows, connects to your source systems and triggers actions |

The business data being validated stays in your environment. The platform holds only configuration metadata, agent health and execution analytics. Source credentials live in the agent's configuration and are never sent to Vaurd.

### Supported systems

| Type | Systems |
| --- | --- |
| Databases | SQL Server, MySQL, PostgreSQL |
| Data warehouses | Databricks, Snowflake, Google BigQuery, Amazon Athena |
| ERP | Microsoft ERP products, via Dataverse |
| APIs | Any HTTP API that returns JSON |
| Actions | Gmail, Outlook, Slack, webhooks and API calls |

## What teams use it for

- [Business operations assurance](https://vaurd.com/use-cases/business-operations-assurance/): every process runs the way you defined it.
- [Cross-system consistency](https://vaurd.com/use-cases/cross-system-consistency/): every system tells the same story.
- [Migration and post go-live assurance](https://vaurd.com/use-cases/migration-assurance/): your new system behaves like the old one did.
- [Notification and communication assurance](https://vaurd.com/use-cases/notification-communication-assurance/): every customer hears the right thing, on time.

## Get started

1. [Sign up](https://app.vaurd.com) and create your organization.
2. Learn the [core concepts](https://vaurd.com/docs/core-concepts/).
3. [Register an agent](https://vaurd.com/docs/registering-agent/) and deploy it with [Docker](https://vaurd.com/docs/docker-deployment/) or [Kubernetes](https://vaurd.com/docs/kubernetes-deployment/). The Helm chart and manifests are in [vaurd-agent-k8s](https://github.com/Vaurd/vaurd-agent-k8s).

## Releases

Releases of the Vaurd platform as a whole, newest first.

<!--
On every platform release, add an entry at the top of this section:

### vX.Y.Z (YYYY-MM-DD)

One sentence on what this release is about.

**New**
- User-facing change

**Fixed**
- User-facing fix

Leave out empty groups. This page is public: describe changes for users, and do
not link to private repositories or pull requests.
-->

### v0.1.1 (2026-12-12)

**New**

- Flows show when a published version has changes that are not yet published.
- Agents have a trigger list, with a details page for each trigger.
- Fetch nodes can send a JSON body with POST requests to HTTP API sources.
- Workspace owners can find and add organization members from workspace settings.

### v0.1.0 (2026-12-10)

**New**

- HTTP APIs are supported as a source type.
- Test runs can use their own event delay and action settings, and can skip delays and retries.
- Agents that the platform cannot reach are shown as unreachable.
- An agent's endpoint can be edited from its details page.
- Agent executions can be searched by flow name.
- The flow builder has a **Tidy up** button that arranges all nodes in one click.
- Organizations can upload a logo.

**Fixed**

- Signing in with different methods under the same verified email no longer creates duplicate users.
- Inactive users can be removed from an organization.
- Flow executions no longer stay in progress forever when delivery retries run out.
