# Developer Platform Engineering Interview Preparation Guide
### Position: Backstage.io Developer — Cotality Driveway Internal Developer Platform
### Companion document — same ## N. / ### N.M format as interview-prep-source.md; open standalone or fold sections into the loader's job-profile picker later.

---

## 1. Backstage.io Fundamentals & Architecture

---

### 1.1 What Backstage Is and the Problem It Solves

Backstage is an open-source framework (created at Spotify, now a CNCF graduated project) for building **internal developer portals**. It is not a single app you configure — it's a platform you build on top of: an app shell, a plugin architecture, and a set of core services (catalog, scaffolder, TechDocs, search, permissions) that you extend with plugins specific to your org.

**The problem it solves:** as an engineering org grows past ~50 engineers, the "where do I find X" problem explodes — which team owns this service, where are its docs, what's its on-call rotation, what template do I use to start a new service, why is this build failing. Without a portal, this knowledge lives in scattered wikis, Slack threads, and tribal memory. Backstage centralizes discovery (the **Software Catalog**) and centralizes bootstrapping (the **Scaffolder**), so both "finding things" and "creating things the right way" have one front door.

Driveway is Cotality's implementation of this idea — Backstage is very likely the engine under the hood, with "Projects Garage," "Self-Service Accelerators," "TechRadar," etc. as branded surfaces over Backstage's catalog, scaffolder, TechDocs, and plugin system.

### 1.2 Core Architecture

Backstage ships as a **monorepo app** with two runtime halves:

| Layer | Runs where | Built with | Responsibility |
|---|---|---|---|
| Frontend (`packages/app`) | Browser | React + Backstage's frontend plugin system | Renders the catalog UI, plugin pages, TechDocs viewer, scaffolder wizard |
| Backend (`packages/backend`) | Node.js server | Backstage backend framework (`@backstage/backend-defaults`) | Serves the catalog API, runs scaffolder jobs, proxies TechDocs storage, auth, search indexing |

Everything else — Jenkins integration, Kubernetes view, cost insights, your own internal tools — is a **plugin**, installed into one or both halves. This is the single most important mental model for the role: you are rarely writing "an app," you are writing or wiring plugins into an existing app shell.

```
packages/
  app/                  ← frontend Backstage app (React)
    src/
      components/
      App.tsx           ← registers plugins, routes, themes
  backend/              ← backend Backstage app (Node.js)
    src/
      index.ts          ← registers backend features (catalog, scaffolder, techdocs...)
plugins/                ← your org's custom plugins live here
  jenkins-status/
  elk-catalog-backend/
  jira-service-desk/
app-config.yaml         ← environment config (integrations, catalog locations, auth)
app-config.production.yaml
catalog-info.yaml       ← Backstage's own self-description (dogfooding)
```

### 1.3 The "New Backend System"

Since Backstage 1.16+, the backend is built with a **modular, dependency-injected system**: instead of one giant `createRouter` per feature wired by hand, each feature registers itself as a *backend plugin* or *backend module* that declares the core services it needs (`coreServices.logger`, `coreServices.httpRouter`, `coreServices.config`, etc.), and the framework wires them together at boot.

```ts
// packages/backend/src/index.ts
import { createBackend } from '@backstage/backend-defaults';

const backend = createBackend();

backend.add(import('@backstage/plugin-catalog-backend/alpha'));
backend.add(import('@backstage/plugin-scaffolder-backend/alpha'));
backend.add(import('@backstage/plugin-techdocs-backend/alpha'));
backend.add(import('@backstage/plugin-auth-backend/alpha'));

// Custom, org-specific backend plugins/modules
backend.add(import('@internal/plugin-elk-catalog-backend'));
backend.add(import('@internal/plugin-jenkins-backend'));

backend.start();
```

```ts
// A minimal custom backend module — this is the shape you'll write repeatedly
import { createBackendModule } from '@backstage/backend-plugin-api';
import { catalogProcessingExtensionPoint } from '@backstage/plugin-catalog-node/alpha';

export const elkCatalogModule = createBackendModule({
  pluginId: 'catalog',
  moduleId: 'elk-entity-provider',
  register(env) {
    env.registerInit({
      deps: { catalog: catalogProcessingExtensionPoint, logger: coreServices.logger },
      async init({ catalog, logger }) {
        catalog.addEntityProvider(new ElkEntityProvider(logger));
      },
    });
  },
});
```

> **Interview answer on Backstage architecture:** "Backstage separates a React frontend app shell from a Node.js backend app shell, and almost every feature — catalog, scaffolder, TechDocs, and every custom integration — is a plugin registered into one of those two shells. The backend uses a dependency-injected module system: you declare what core services you need (HTTP router, logger, config, database) and the framework wires them for you. That's what makes it tractable to keep adding integrations like Jenkins, ELK, or Jira without the app turning into a monolith — each integration is an isolated, independently testable module."

---

## 2. Software Catalog & Entity Model

---

### 2.1 Entities — The Core Abstraction

Everything in the catalog — services, APIs, libraries, teams, users, data pipelines — is represented as an **Entity**: a YAML descriptor following a fixed schema, typically committed as `catalog-info.yaml` alongside the source code it describes (docs-as-code, catalog-as-code).

```yaml
# catalog-info.yaml — lives at the root of a service repo
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: driveway-portal-frontend
  description: Frontend for the Driveway internal developer portal
  annotations:
    github.com/project-slug: cotality/driveway-portal-frontend
    backstage.io/techdocs-ref: dir:.
    jenkins.io/job-full-name: driveway/portal-frontend
  tags:
    - typescript
    - react
    - backstage-plugin
spec:
  type: website
  lifecycle: production
  owner: group:platform-team
  system: driveway-platform
  dependsOn:
    - component:default/driveway-portal-backend
  providesApis:
    - portal-frontend-api
```

### 2.2 The Standard Entity Kinds

| Kind | Represents |
|---|---|
| `Component` | A piece of software with its own lifecycle — a service, library, or website |
| `API` | A contract (REST/GraphQL/gRPC/AsyncAPI) exposed or consumed by Components |
| `Resource` | Infrastructure a Component depends on — a database, S3 bucket, Kafka topic, or (relevant here) an Elasticsearch cluster |
| `System` | A logical grouping of Components/APIs/Resources that together deliver a capability (e.g. `driveway-platform`) |
| `Domain` | A grouping of Systems by business area |
| `Group` | A team or org unit — used for ownership |
| `User` | An individual, usually synced from an identity provider |

`spec.owner`, `spec.system`, `dependsOn`, `providesApis`/`consumesApis` are what turn a pile of YAML files into a **navigable dependency graph** — this is the payoff of the whole model: click into a service and see who owns it, what it depends on, and what depends on it.

### 2.3 How Entities Get Into the Catalog

Two mechanisms, and knowing when to use which is a real interview question:

1. **Static locations** — you register a URL/path pointing at a `catalog-info.yaml` (via `app-config.yaml` `catalog.locations`, or a UI "Register Existing Component" flow). Good for onboarding existing repos one at a time.
2. **Entity Providers** — a backend module that programmatically produces entities from an external system (an org's GitHub, a Kubernetes cluster, a cloud account, or — directly relevant to the ELK deliverable — an Elasticsearch cluster's indices/data streams). This is how you get catalog entries that aren't hand-written YAML and stay in sync automatically.

```ts
// Skeleton EntityProvider shape used for the ELK integration deliverable
import { EntityProvider, EntityProviderConnection } from '@backstage/plugin-catalog-node';

export class ElkEntityProvider implements EntityProvider {
  private connection?: EntityProviderConnection;

  getProviderName() { return 'elk-entity-provider'; }

  async connect(connection: EntityProviderConnection) {
    this.connection = connection;
    await this.run();
  }

  async run() {
    if (!this.connection) return;
    const indices = await this.fetchElasticsearchIndices(); // calls ES cat/indices API
    const entities = indices.map(idx => ({
      entity: {
        apiVersion: 'backstage.io/v1alpha1',
        kind: 'Resource',
        metadata: {
          name: idx.name,
          annotations: { 'elk.cotality.com/index': idx.name },
        },
        spec: { type: 'elasticsearch-index', owner: 'group:platform-team' },
      },
      locationKey: 'elk-entity-provider',
    }));

    // full() replaces the entire set this provider owns each run — idempotent sync
    await this.connection.applyMutation({ type: 'full', entities });
  }
}
```

### 2.4 Interview Q&A — Software Catalog

**Why model infrastructure as Resource entities instead of just linking out to a dashboard?**
Because the value of the catalog is the *graph*, not the list. A Resource entity can be attached via `dependsOn`/`dependencyOf` to the Components that actually use it, so an engineer looking at a service sees "this depends on Elasticsearch cluster X" directly, and an SRE looking at that cluster sees every Component affected by touching it. A link in a wiki gives you neither direction.

**What's the tradeoff between static `catalog-info.yaml` files and an Entity Provider?**
Static files are simple, versioned with the code, and editable by the owning team with a normal PR — good default for services your org's teams directly maintain. Entity Providers are the right tool when the source of truth lives in an external system you don't want teams to hand-maintain YAML for (cloud inventory, an ELK cluster's live index list, a CI system's job list) — the provider keeps the catalog truthful without anyone remembering to update a file.

**What happens if two entities claim the same name?**
Backstage entity references are unique per `kind:namespace/name`. Providers and static locations both write into the same catalog store; collisions are treated as a `location` conflict and surfaced as a catalog processing error — which is why entity providers scope their entities under a stable, provider-specific `locationKey`, so re-runs cleanly replace only what that provider owns rather than colliding with hand-authored entities.

---

## 3. Backstage Plugins — Frontend, Backend & Custom Extensions

---

### 3.1 The Plugin Model

A Backstage plugin is a self-contained package that extends either the frontend app, the backend app, or both. Plugins are how Backstage stays a *platform* rather than a monolith — Jenkins support, Kubernetes views, cost insights, and your org's own tools (ELK catalog sync, Terraform runner, JIRA Service Desk widget) are all plugins, installed the same way core features are.

```bash
# Scaffold a new frontend plugin into plugins/
yarn new --select plugin

# Scaffold a new backend plugin
yarn new --select backend-plugin

# Scaffold a plugin that extends an existing plugin (a "module")
yarn new --select backend-module
```

### 3.2 Frontend Plugins — Extension Points

Frontend plugins don't just render standalone pages — they **contribute** to existing surfaces via extension points: a tab on the entity page, a card in a layout, a route, a sidebar item.

```tsx
// plugins/jenkins-status/src/plugin.ts
import { createPlugin, createRoutableExtension } from '@backstage/core-plugin-api';

export const jenkinsStatusPlugin = createPlugin({
  id: 'jenkins-status',
  routes: { entityContent: rootRouteRef },
});

export const EntityJenkinsStatusContent = jenkinsStatusPlugin.provide(
  createRoutableExtension({
    name: 'EntityJenkinsStatusContent',
    component: () => import('./components/JenkinsStatusPage').then(m => m.JenkinsStatusPage),
    mountPoint: rootRouteRef,
  }),
);
```

```tsx
// packages/app/src/components/catalog/EntityPage.tsx — wiring the extension into every Component page
<EntityLayout.Route path="/ci-cd" title="CI/CD">
  <EntityJenkinsStatusContent />
</EntityLayout.Route>
```

This pattern — "build a plugin, then mount it as a tab on the entity page" — is exactly the shape of two of the JD's listed deliverables: the Jenkins/CI-CD integration and the JIRA Service Desk integration both become an `Entity*Content` tab keyed off an annotation on the entity (`jenkins.io/job-full-name`, `jira.com/project-key`).

### 3.3 Backend Plugins — Exposing an API

```ts
// plugins/jenkins-backend/src/service/router.ts
import { HttpAuthService, LoggerService } from '@backstage/backend-plugin-api';
import express from 'express';
import Router from 'express-promise-router';

export async function createRouter({ logger, httpAuth }: { logger: LoggerService; httpAuth: HttpAuthService }) {
  const router = Router();
  router.use(express.json());

  router.get('/builds/:jobFullName', async (req, res) => {
    const credentials = await httpAuth.credentials(req, { allow: ['user'] });
    logger.info(`Fetching Jenkins builds for ${req.params.jobFullName}`, { actor: credentials.principal });
    const builds = await fetchJenkinsBuilds(req.params.jobFullName);
    res.json(builds);
  });

  return router;
}
```

The frontend plugin's page calls this route through Backstage's `discoveryApi` (`await discoveryApi.getBaseUrl('jenkins-status')`), never hardcoding a host — so the same plugin works in local dev, staging, and prod without change.

### 3.4 Building vs. Adopting Community Plugins

A recurring judgment call in this role: Backstage has a large plugin ecosystem (Backstage's own catalog of plugins, RoadieHQ's open-source plugins, vendor plugins). Before building `jenkins-status` or a JIRA widget from scratch, the first move is checking whether an existing, maintained plugin covers 80% of the need — then either adopting it directly, forking it, or wrapping it with a thin org-specific module. Building everything in-house is rarely the efficient answer, and reviewing "should we build or adopt" is itself a technical-leadership responsibility in this role.

> **Interview answer on plugin architecture:** "Every integration in this JD — ELK, Jenkins, Terraform, JIRA Service Desk — follows the same shape: a backend plugin that talks to the external system's API and exposes a small internal REST surface, plus a frontend plugin that mounts as a tab or card on the entity page, keyed off an annotation like `jenkins.io/job-full-name`. Before writing one from scratch I'd check the existing plugin ecosystem — Backstage's own registry and RoadieHQ's plugins cover a lot of this ground already — and only build custom where our internal systems or auth model genuinely diverge from what's available."

---

## 4. Software Templates / Scaffolder — Self-Service Accelerators

---

### 4.1 What the Scaffolder Does

The Scaffolder is Backstage's project-bootstrapping engine — it's the mechanism behind "Self-Service Accelerators" in the Driveway description. A **Template** is a YAML spec describing a wizard (input form) and a sequence of steps (fetch a skeleton, template-substitute variables, publish to a new repo, register the result in the catalog).

```yaml
# templates/nestjs-service/template.yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: nestjs-service
  title: New NestJS Backend Service
  description: Bootstraps a NestJS service with our standard TypeScript config, CI, and catalog registration
spec:
  owner: group:platform-team
  type: service
  parameters:
    - title: Service details
      required: [name, owner]
      properties:
        name:
          type: string
          description: Unique service name
        owner:
          type: string
          ui:field: OwnerPicker      # renders a catalog-aware picker in the wizard UI
  steps:
    - id: fetch
      name: Fetch Skeleton
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
          owner: ${{ parameters.owner }}

    - id: publish
      name: Publish to GitHub
      action: publish:github
      input:
        repoUrl: github.com?owner=cotality&repo=${{ parameters.name }}
        defaultBranch: main

    - id: register
      name: Register in Catalog
      action: catalog:register
      input:
        repoContentsUrl: ${{ steps.publish.output.repoContentsUrl }}
        catalogInfoPath: /catalog-info.yaml
```

### 4.2 Custom Scaffolder Actions

When a template needs to do something no built-in action covers — this is where the **"build render scripts"** and **"run Terraform scripts"** deliverables live — you write a **custom action**: a Node.js function registered with the scaffolder backend.

```ts
// plugins/scaffolder-backend-module-terraform/src/actions/runTerraform.ts
import { createTemplateAction } from '@backstage/plugin-scaffolder-node';
import { z } from 'zod';
import { execFile } from 'child_process';

export const createRunTerraformAction = () =>
  createTemplateAction({
    id: 'terraform:run',
    schema: {
      input: z.object({
        workingDirectory: z.string(),
        command: z.enum(['plan', 'apply']),
      }),
    },
    async handler(ctx) {
      const { workingDirectory, command } = ctx.input;

      // Never interpolate user input into a shell string — execFile with an argv array
      // avoids shell injection entirely, and the workspace is scoped to ctx.workspacePath.
      await new Promise<void>((resolve, reject) => {
        execFile('terraform', [command, '-auto-approve', '-no-color'], {
          cwd: `${ctx.workspacePath}/${workingDirectory}`,
        }, (err, stdout, stderr) => {
          ctx.logStream.write(stdout);
          if (stderr) ctx.logStream.write(stderr);
          if (err) return reject(err);
          resolve();
        });
      });

      ctx.output('completed', true);
    },
  });
```

The scaffolder streams `ctx.logStream` back to the wizard UI in real time — so "Build a capability to run Terraform scripts" from the deliverables list is naturally a **custom scaffolder action** (self-service, form-driven, one-shot) rather than a general-purpose plugin page, unless the requirement grows into ongoing plan/apply/drift-detection workflows, which pushes it toward a dedicated backend service instead (see §11.3).

### 4.3 Interview Q&A — Scaffolder

**How do you keep templates from becoming a maintenance burden as the org grows?**
Treat templates like a product with its own lifecycle: version them, keep a `skeleton/` per template in its own repo (or a shared templates repo), write acceptance tests that actually run `fetch:template` + `publish` steps against a scratch org/repo in CI, and require the same code review bar as production code — a broken template blocks every team trying to bootstrap a new service that day.

**Why is `execFile` used instead of `exec` in the Terraform action?**
`exec` runs a full shell string, so any parameter that reaches it unsanitized is a command-injection vector. `execFile` takes the binary and an argv array directly — no shell interpretation — which is the correct default for any custom action that shells out, especially one exposed to end users through a self-service form.

---

## 5. TechDocs — Docs-as-Code

---

### 5.1 The Model

TechDocs lets teams write documentation in Markdown, next to the code, and have Backstage build and serve it as part of the entity page — no separate CMS, no docs that drift because updating them means leaving the repo.

```yaml
# catalog-info.yaml
metadata:
  annotations:
    backstage.io/techdocs-ref: dir:.   # docs live in this same repo
```

```yaml
# mkdocs.yml — TechDocs builds on MkDocs under the hood
site_name: 'Driveway Portal Frontend'
nav:
  - Home: index.md
  - Architecture: architecture.md
plugins:
  - techdocs-core
```

### 5.2 Build Pipeline

Two supported modes: **local builder** (Backstage builds docs on-demand when a page is viewed — fine for small orgs, not for scale) and **CI/CD-generated + published to cloud storage** (a pipeline step runs `techdocs-cli generate` then `techdocs-cli publish` to S3/GCS, and the TechDocs backend just serves pre-built static sites). For an org the size implied by "Driveway" and a Jenkins deliverable already on the roadmap, wiring TechDocs generation into the same Jenkins pipeline being integrated for CI/CD status is the natural design — one pipeline step publishes docs, another reports build status back to the catalog page.

> **Interview answer on TechDocs:** "The value proposition is that docs live where the code lives and get updated in the same PR as the code change, which is the only realistic way to keep docs from rotting. Practically that means TechDocs generation belongs in CI, not as an on-demand build — publish pre-built static output to cloud storage and let the TechDocs backend just serve it, which also means it scales independently of how many engineers are browsing docs at once."

---

## 6. Spec-Driven Development

---

### 6.1 What It Is and Why It's Listed as Nice-to-Have Here

Spec-driven development inverts the usual "code first, document later" flow: **every feature starts from a written spec**, the spec is reviewed and versioned like code, and every downstream artifact — architecture decisions, task breakdown, the implementation itself — must trace back to a line in that spec. The goal is traceability ("why does this code exist — which requirement does it satisfy") and making AI coding assistants dramatically more effective, because a precise spec is the highest-leverage context you can hand an agent before it writes code.

Two named frameworks called out in the JD:

- **SpecKit** (GitHub's Spec Kit) — a CLI/workflow that structures AI-assisted development as `specify → plan → tasks → implement`: a `/specify` step produces a structured spec from a prompt, `/plan` produces a technical plan against that spec, `/tasks` breaks the plan into an ordered task list, and `/implement` executes tasks with the spec and plan as durable context — so the coding agent isn't reasoning from a one-line prompt, it's reasoning from an approved spec.
- **BMAD-METHOD** ("Breakthrough Method for Agile AI-Driven Development") — an open framework organizing AI-driven delivery into agent *personas* per SDLC phase (analyst, PM, architect, scrum-master/story-writer, dev, QA), each phase producing a durable artifact (product brief → PRD → architecture doc → sharded stories with acceptance criteria → implementation → QA gate) that the next phase consumes. The throughline is the same as SpecKit: nothing gets implemented without an upstream artifact it's traceable to, and phase transitions are explicit gates, not vibes.

### 6.2 Why This Matters for a Platform-Engineering Role Specifically

A developer portal is exactly the kind of system where untraceable, spec-less feature work compounds into chaos — it has many stakeholders (every team that uses it), many integrations (catalog, scaffolder, TechDocs, Jenkins, JIRA, ELK, Terraform), and a high blast radius when something changes (breaking the scaffolder breaks everyone's ability to start new services, today). Practicing spec-driven development here isn't process for its own sake — it's the difference between "the Jenkins integration's behavior is whatever the code happens to do" and "the Jenkins integration does X because spec section 3.2 says so, and here's the story and the test that trace back to it."

### 6.3 A Minimal Spec-to-Code Trace, End to End

```markdown
<!-- spec.md -->
## Requirement FR-12
The entity page's CI/CD tab MUST show the last 5 Jenkins builds for the annotated
job, with status, duration, and a link to the Jenkins console output.
```

```markdown
<!-- story: STORY-042, traces to FR-12 -->
As a developer viewing my service's entity page,
I want to see recent Jenkins build history,
So that I don't have to leave Backstage to check CI status.

Acceptance Criteria:
- AC1: Given an entity with a `jenkins.io/job-full-name` annotation,
       the CI/CD tab shows the 5 most recent builds (FR-12)
- AC2: Each build row shows status, duration, and a working link to Jenkins
```

```ts
// implementation comment ties the code back to the traced requirement
// Implements STORY-042 / FR-12 — last 5 builds, status + duration + console link
export function JenkinsBuildList({ jobFullName }: { jobFullName: string }) { /* ... */ }
```

That comment-level trace is deliberately lightweight — the point isn't heavyweight ceremony, it's that anyone reading the code, six months later, in a PR review, or debugging a regression, can walk backward to the requirement that justified the behavior, instead of guessing at original intent.

### 6.4 Interview Q&A — Spec-Driven Development

**Doesn't writing a full spec for every feature slow teams down?**
It slows down the first hour and speeds up every hour after. Most velocity loss on a platform team comes from rework — building the wrong thing, or an AI agent confidently generating code against an assumption nobody stated — not from the time spent writing three paragraphs of spec. The frameworks named in the JD (SpecKit, BMAD) also keep the spec lightweight and structured rather than a heavyweight Word-doc process, specifically so it stays fast enough to actually use.

**How does spec-driven development change how you use an AI coding assistant day to day?**
Without a spec, the assistant's context is whatever's in the current file plus a short prompt — it's guessing at intent. With a spec (and, in BMAD's model, an architecture doc and a story with acceptance criteria) checked into the repo, you point the assistant at those artifacts and it has the same source of truth a human engineer would use — this is the actual mechanism by which spec-driven development "so you easily work with Agents, Skills, MCP" as the JD phrases it: the spec is the context the agent needs to be trustworthy at all.

---

## 7. AI Coding Assistants & Agentic Developer Workflows

---

### 7.1 The Landscape: Copilot, Claude Code, and "Agents, Skills, MCP"

The JD names GitHub Copilot and Claude Code specifically, and calls out three capabilities worth being precise about, because they're frequently conflated:

| Concept | What it actually is |
|---|---|
| **Agent** | An LLM given a tool-use loop — it can read files, run commands, edit code, and decide its *next* action based on the *previous* action's result, rather than producing one static completion. Copilot's "agent mode" and Claude Code are both agents in this sense: multi-step, tool-driven, autonomous within guardrails. |
| **Skill** | A packaged, reusable set of instructions (and sometimes scripts/resources) for a specific recurring task, invoked on demand rather than always loaded — lets an agent stay effective on a narrow, well-specified job (e.g., "how our team does a code review," "how to cut a release") without bloating every single prompt with instructions irrelevant to most tasks. |
| **MCP (Model Context Protocol)** | An open, standardized protocol for connecting an AI agent to external tools and data sources — a database, an internal API, a ticketing system — as **MCP servers** the agent can call, instead of every agent/tool combination needing a bespoke integration. It's the connector layer that makes "the agent can look up a JIRA ticket" or "the agent can query the catalog" a standard, swappable capability rather than one-off glue code. |

### 7.2 Why This Cluster of Skills Is Must-Have for This Role, Not Just Nice-to-Have

A developer portal team is unusually well positioned to make agentic AI workflows *organization-wide* rather than per-engineer: if the catalog, scaffolder, and TechDocs are exposed as MCP tools, any engineer's coding agent can answer "who owns this service," "what's the standard way to bootstrap a new NestJS service," or "what does this API's spec actually say" — turning the portal from a UI you visit into context an agent can pull on demand. Concretely, that could look like an internal MCP server backed by the catalog's backend API (list entities, get an entity's owner, list its APIs), which any team's Claude Code or Copilot session can attach to.

```json
// Example: exposing the Backstage catalog as an MCP server other tools can attach to
{
  "mcpServers": {
    "backstage-catalog": {
      "command": "node",
      "args": ["./mcp-servers/backstage-catalog/dist/index.js"],
      "env": { "BACKSTAGE_BACKEND_URL": "https://driveway.cotality.internal" }
    }
  }
}
```

```ts
// mcp-servers/backstage-catalog/src/index.ts — sketch of an MCP tool wrapping the catalog API
server.registerTool('get-entity-owner', {
  description: 'Look up the owning team for a Backstage catalog entity',
  inputSchema: { name: z.string(), kind: z.string() },
}, async ({ name, kind }) => {
  const entity = await catalogClient.getEntityByRef(`${kind}:default/${name}`);
  return { owner: entity?.spec?.owner ?? 'unknown' };
});
```

### 7.3 Team Productivity Workflows in Practice

- **Code review**: an agent-assisted first pass (style, obvious bugs, missing tests) before a human reviewer — not replacing review, compressing the low-value part of it.
- **Onboarding a new plugin**: point Copilot/Claude Code at the existing plugin skeleton plus the relevant Backstage docs, and have it scaffold the boilerplate (`plugin.ts`, route registration, entity-page wiring) so the engineer's first PR is the actual business logic, not ceremony.
- **Spec-to-task workflows** (tying directly back to §6): using an agent to turn an approved spec/architecture doc into a sharded task list is exactly what frameworks like BMAD or SpecKit automate — and is worth being able to describe concretely in an interview, since it's the connective tissue between "spec-driven development" and "AI coding assistants" as two separate JD bullets that are actually one workflow.

> **Interview answer on AI-assisted workflows:** "I treat the agent as a tool-using collaborator, not autocomplete — it's most valuable when it has real context: a spec, an architecture doc, or in this case an MCP connection straight into the catalog API, so it can answer 'who owns this' or scaffold a new plugin against our actual conventions instead of generic boilerplate. Standardizing that access via MCP means every engineer's assistant gets the same grounded context instead of everyone hand-rolling their own scripts to query the catalog."

### 7.4 Interview Q&A — AI Coding Assistants & MCP

**What's the actual difference between an MCP server and a plain internal API?**
Nothing about the transport is magic — an MCP server is often just a thin wrapper around an existing internal API. The value is the *standard interface*: any MCP-compatible agent (Claude Code, Copilot, others) can discover and call its tools the same way, with the same auth and permission model, instead of every agent needing bespoke glue code per internal system. It's the same argument for standardization as REST vs. bespoke RPC — consistency at the boundary is what lets tooling compose.

**Where would you draw the line on agent autonomy in this codebase?**
Read-heavy, low-blast-radius tasks (looking up ownership, summarizing a spec, drafting a PR description) are fine fully autonomous. Anything that mutates shared state — publishing a new repo via the scaffolder, running `terraform apply`, filing a JIRA Service Desk request — should require a human-in-the-loop confirmation step, the same principle as least-privilege access control applied to an agent instead of a person.

---

## 8. Node.js Backend Development for Internal Platforms

---

### 8.1 What's Different About Backend Work in This Role

Node.js backend skills here are applied inside Backstage's backend framework rather than a greenfield service — you're writing backend plugins/modules (§3.3), custom scaffolder actions (§4.2), and entity providers (§2.3), all of which follow Backstage's conventions for dependency injection, logging, auth, and HTTP routing rather than a standalone Express/NestJS app's conventions. The underlying skill (async I/O, API design, error handling, testing) transfers directly; the wiring is Backstage-specific.

### 8.2 Core Patterns Worth Being Fluent In

```ts
// Calling an external system safely: timeouts, typed errors, no silent failures
async function fetchJenkinsBuilds(jobFullName: string): Promise<JenkinsBuild[]> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 5000);

  try {
    const res = await fetch(`${JENKINS_BASE_URL}/job/${jobFullName}/api/json`, {
      signal: controller.signal,
      headers: { Authorization: `Bearer ${jenkinsToken}` },
    });
    if (!res.ok) throw new JenkinsApiError(`Jenkins returned ${res.status}`, res.status);
    return parseBuilds(await res.json());
  } finally {
    clearTimeout(timeout);
  }
}
```

```ts
// Backend plugins are request-scoped and auth-aware by default — always
// check the calling principal, don't assume every caller is trusted
router.post('/terraform/apply', async (req, res) => {
  const credentials = await httpAuth.credentials(req, { allow: ['user'] });
  const allowed = await permissions.authorize(
    [{ permission: terraformApplyPermission }],
    { credentials },
  );
  if (allowed[0].result !== AuthorizeResult.ALLOW) {
    return res.status(403).json({ error: 'not authorized to run terraform apply' });
  }
  // ...proceed
});
```

### 8.3 Interview Q&A — Node.js Backend

**Why does the timeout/AbortController pattern matter more here than in a typical service?**
Backend plugins in a developer portal are almost always calling out to *other* systems — Jenkins, JIRA, an ELK cluster, GitHub — any of which can be slow or down. Because the portal is the front door many engineers hit dozens of times a day, one slow upstream integration without a timeout can degrade the whole page load for everyone browsing the catalog, not just the one feature calling it.

---

## 9. TypeScript Standards & Frontend Architecture Leadership

---

### 9.1 What "Own Frontend Architecture Decisions" Means Concretely

The JD frames this as a technical-lead responsibility, not just an IC skill: component structure, state management, TypeScript standards, and performance, for the frontend half of an internal portal used by every engineer in the org — plus reviewing code, setting standards, and mentoring. Concretely that plays out as:

- **Component structure**: deciding how custom plugins compose with Backstage's own component library (Material UI-based) so the portal stays visually and structurally consistent across a dozen teams' plugins, rather than each plugin reinventing layout conventions.
- **State management**: most plugin-local state fits React state/context; cross-plugin shared state (current user's permissions, feature flags, org-wide theme) belongs in app-level providers registered once in `packages/app`, not duplicated per plugin.
- **TypeScript standards**: a shared `tsconfig.json` and lint config enforced at the monorepo root (Backstage apps are Yarn workspaces), `strict: true` non-negotiable, exported plugin APIs fully typed since other teams' plugins may consume them.
- **Performance**: because every plugin renders inside one shared app shell, a slow or over-fetching plugin degrades the whole portal — code-splitting per plugin route, and treating each new plugin's bundle size and initial fetch cost as a review criterion, not an afterthought.

### 9.2 Setting Standards Others Actually Follow

```ts
// Example: a shared type contract every entity-page plugin must satisfy,
// enforced at compile time rather than by convention alone
export interface EntityContentPlugin {
  id: string;
  title: string;
  isApplicable: (entity: Entity) => boolean;
  Component: React.ComponentType<{ entity: Entity }>;
}
```

Publishing a typed contract like this — rather than a wiki page describing "how plugins should be shaped" — is the difference between a standard that's enforced by the compiler and one that's enforced by hope. This is a good concrete example to have ready for "how do you set frontend standards across teams" in an interview: prefer types and lint rules that fail a build over documentation that can be skimmed and ignored.

### 9.3 Interview Q&A — Frontend Leadership

**How do you review a plugin PR from a team you don't work with day-to-day?**
Same bar as any PR, focused on the boundary that matters most for a platform: does it follow the `EntityContentPlugin` contract (or whichever shared interface applies), does it call the backend through `discoveryApi` rather than a hardcoded URL, does it handle its own loading/error states instead of assuming the API always succeeds fast, and does its bundle avoid pulling in a heavy dependency the app shell already provides. Domain-specific logic inside the plugin is the owning team's call; the shared-surface conventions are the platform team's to enforce.

**How do you mentor engineers who are new to Backstage's plugin model specifically, versus new to frontend engineering generally?**
Different gaps. An experienced React engineer new to Backstage usually needs a walkthrough of the extension-point model (§3.2) — where does a plugin "plug in," what does `createRoutableExtension` actually wire together — because it's an unusual mental model even for strong React developers. Pairing on scaffolding one plugin end-to-end, from `yarn new` to a mounted entity-page tab, closes that gap faster than documentation alone.

---

## 10. Cloud Platforms, Application Hosting & Deployment

---

### 10.1 What's Actually Being Asked For

"Working with Cloud Platforms, application hosting and deployment expertise" as a must-have, generically stated, most likely means: comfortable deploying and operating the Backstage app itself (frontend + backend, both need to run somewhere continuously) plus whatever cloud resources its integrations touch (object storage for TechDocs, a database for the catalog, secrets management for integration tokens). Backstage itself is cloud-agnostic — it runs on Kubernetes, ECS, a VM, wherever — so depth on *a* major cloud platform's core primitives (compute, storage, networking, IAM, secrets) matters more than which specific one.

### 10.2 The Backstage-Specific Deployment Shape

| Concern | Typical answer |
|---|---|
| Frontend + backend runtime | Usually containerized (see Docker section of the companion doc) and run on Kubernetes or an equivalent container platform |
| Catalog database | PostgreSQL — Backstage's default and recommended production database |
| TechDocs storage | Object storage (S3-compatible) rather than local disk, so docs survive pod restarts and scale independently |
| Secrets (Jenkins tokens, JIRA API keys, GitHub app credentials) | A secrets manager / vault integrated at deploy time, injected as env vars — never committed to `app-config.yaml` |
| Environment-specific config | Backstage's own layered config (`app-config.yaml`, `app-config.production.yaml`, env var substitution `${JENKINS_TOKEN}`) |

### 10.3 Interview Q&A — Cloud & Deployment

**Why does TechDocs storage matter as a specific cloud decision?**
Because the "local builder" mode (§5.2) writes generated docs to local disk on the backend pod — which breaks the moment you run more than one replica or the pod restarts, since different requests can hit different pods with different (or no) generated docs. Object storage decouples "where docs are generated" from "where docs are served from," which is a prerequisite for running the backend at any real scale or with any real availability guarantee.

---

## 11. Terraform & Infrastructure as Code

---

### 11.1 Core Concepts, Briefly

Terraform declares infrastructure as code: `.tf` files describe desired state, `terraform plan` diffs desired vs. actual, `terraform apply` reconciles them, and state (what Terraform believes exists) is tracked in a state file — which for any team beyond a single engineer must live in shared remote backend storage (S3 + DynamoDB lock table, Terraform Cloud, etc.), never local disk, or two engineers' applies will race and corrupt state.

```hcl
# Example: the kind of resource this deliverable might actually provision —
# an Elasticsearch index template as code, tying back to the ELK deliverable
resource "elasticstack_elasticsearch_index_template" "service_logs" {
  name = "service-logs"
  index_patterns = ["service-logs-*"]
  template {
    settings = jsonencode({ number_of_shards = 1, number_of_replicas = 1 })
  }
}
```

### 11.2 "Build a Capability to Run Terraform Scripts" — Designing the Feature

This deliverable is explicitly about *self-service*, so the design question isn't "how do I run terraform" (trivial — `execFile('terraform', [...])`, §4.2), it's **what guardrails make it safe to let developers self-serve infrastructure changes**:

1. **Scoped, least-privilege credentials** — the identity Terraform assumes when run from the portal should be able to touch only the resource types/scopes a self-service form exposes, never a broad admin role.
2. **Plan before apply, always** — surface the `terraform plan` diff to the requester and require explicit confirmation (or even a second approver for anything touching production) before `apply` runs; never wire a form directly to `apply`.
3. **State isolation per workspace/environment** — a self-service action needs its own state scoping (Terraform workspaces, or a state key per generated resource) so one team's self-service run can't collide with or drift another's.
4. **Auditability** — every plan/apply triggered through the portal should be logged with who ran it, what changed, and a link back to the resulting state — the same traceability principle from spec-driven development (§6), applied to infrastructure changes.

### 11.3 Scaffolder Action vs. Standalone Backend Service

A one-shot "provision a queue for my new service" self-service form fits the custom scaffolder action pattern from §4.2 — it runs once as part of bootstrapping. An ongoing "manage this infrastructure over time, see drift, re-plan on demand" capability outgrows a scaffolder action (which is designed for a single wizard run) and is better modeled as its own backend plugin with persistent job state — same distinction as "run a script" vs. "operate a service," and worth stating explicitly if asked to design this feature in an interview.

### 11.4 Interview Q&A — Terraform

**What's the single most common mistake teams make wiring Terraform into a self-service tool?**
Skipping the plan-review step to make the UX feel more "one-click." Self-service infrastructure is exactly where a silent, unreviewed `apply` does the most damage, because the person triggering it may not be equipped to read a raw Terraform plan even if they wanted to — the platform's job is to make that diff legible (what resource, what change, blast radius) before anything actually applies.

---

## 12. ELK Stack (Elasticsearch, Logstash, Kibana)

---

### 12.1 The Three Components

| Component | Role |
|---|---|
| **Elasticsearch** | Distributed search/analytics engine — stores and indexes documents (typically logs, but any JSON) for fast full-text and aggregation queries |
| **Logstash** | Ingest pipeline — collects, parses/transforms, and ships data into Elasticsearch (increasingly supplemented or replaced by lighter shippers like Filebeat/Fluentd feeding the same pipelines) |
| **Kibana** | Visualization and exploration UI over Elasticsearch — dashboards, log search, alerting |

### 12.2 "Integrate ELK Entities Into Backstage Catalogue" — Designing the Feature

This is the §2.3 Entity Provider pattern applied concretely. The design questions worth having answers ready for:

- **What's an "ELK entity," concretely?** Most useful candidates: Elasticsearch indices/data streams and their retention policies (as `Resource` entities dependent-on by the Components that write to them), and Kibana dashboards relevant to a service (as annotations/links on that service's `Component` entity, e.g. `kibana.cotality.com/dashboard-url`) — so an engineer on a service's entity page can jump straight to its logs dashboard.
- **Sync cadence.** An Entity Provider's `run()` (§2.3) polls on an interval (or reacts to a webhook if the ELK side can emit one) — poll interval is a real tradeoff: too frequent and you're hammering the ES cluster's `_cat` APIs for metadata that rarely changes; too infrequent and newly created indices lag behind in the catalog.
- **Ownership mapping.** Elasticsearch itself has no concept of a Backstage `owner` — the provider needs a convention (an index naming pattern, an ES index alias/metadata field, or a lookup table) to assign `spec.owner` correctly, or every synced entity ends up unowned, which defeats the catalog's core value.

> **Interview answer on the ELK integration:** "I'd model this as a custom Entity Provider — the same mechanism Backstage uses for its own GitHub/Kubernetes discovery — that polls Elasticsearch's cluster APIs for indices and data streams and syncs them in as Resource entities, linked via `dependsOn` to the Components that actually write to them. The harder design problem isn't the sync mechanics, it's ownership mapping — Elasticsearch has no native concept of a Backstage team owner, so the provider needs a convention, like an index naming scheme or a metadata tag, to avoid producing a pile of unowned catalog entries that nobody trusts."

---

## 13. CI/CD Integration — Jenkins

---

### 13.1 The Annotation-Driven Pattern

Backstage's existing Jenkins plugin (and the shape you'd replicate for a custom one) follows the standard pattern from §3.2: an annotation on the entity (`jenkins.io/job-full-name: driveway/portal-frontend`) tells the plugin which Jenkins job to query, and a backend route proxies the Jenkins API (build history, current status, console log link) so the frontend never talks to Jenkins directly (avoiding CORS issues and keeping Jenkins credentials server-side only).

### 13.2 What "Integrate Jenkins/CI-CD Capabilities" Likely Covers

- Build status badge on the entity's overview tab (last build: success/failure/running, duration).
- A CI/CD tab with recent build history and a link to full console output.
- Possibly triggering a build from the portal (a "Run" button) — which reintroduces the same guardrail question as Terraform apply (§11.2): who's authorized to trigger a production pipeline from a self-service UI, and is that action logged with an actor identity.

### 13.3 Interview Q&A — Jenkins/CI-CD

**Why proxy Jenkins through the backend instead of calling its API directly from the browser?**
Jenkins credentials (API tokens) must never reach the browser — a backend proxy keeps them server-side, and it also sidesteps CORS restrictions Jenkins wasn't designed to handle for arbitrary frontend origins. It's the same "backend plugin fronts an external system" shape used for ELK and JIRA — a deliberate, repeated architectural pattern across this JD's integrations, not a coincidence.

---

## 14. JIRA Service Desk Integration

---

### 14.1 Two Distinct Integration Shapes

"JIRA Service Desk" (Jira Service Management) integration into a developer portal typically means one or both of:

1. **Read/display** — show open tickets linked to a service on its entity page (via a `jira.com/project-key` annotation and the JSM REST API), the same annotation-driven read pattern as Jenkins.
2. **Write/self-service** — let an engineer *create* a Service Desk request from within the portal (e.g., "request a new Elasticsearch index," "request production access") by calling JSM's request-creation endpoint (`/rest/servicedeskapi/request`) with the correct `requestTypeId` and `serviceDeskId`, turning a form embedded in Backstage into a properly tracked ITSM ticket instead of a Slack message that goes untracked.

### 14.2 Design Considerations Specific to Write-Path Integrations

The write path is the more interesting design problem: it means the portal is originating tickets on behalf of a user, so the integration needs to (a) authenticate as that user or a service account acting explicitly on their behalf (never a shared generic account with no attribution), and (b) map portal-side form fields to JSM's request-type schema, which varies per service desk and per request type — brittle if hardcoded, so a config-driven mapping (which fields exist for which `requestTypeId`) ages much better than hardcoded per-form logic.

> **Interview answer on the JIRA Service Desk integration:** "The read side — showing open tickets on a service's entity page — is the same annotation-and-backend-proxy pattern as the Jenkins integration. The write side is more interesting: letting engineers file a Service Desk request from inside the portal only pays off if it's properly attributed to the requesting user and mapped correctly to that service desk's request-type schema, which I'd keep config-driven rather than hardcoded, since request types and their fields differ per team's service desk and change over time."

---

## 15. Mapping to Driveway's Typical Deliverables — Scenario Prep

---

This section restates the JD's five deliverables as direct "how would you approach this" prompts, since they are the most likely live-coding/system-design questions in the actual interview.

**"Integrate ELK entities into Backstage catalogue" — walk me through your approach.**
Custom Entity Provider (§2.3, §12.2): poll Elasticsearch's cluster/indices APIs on an interval, map indices/data streams to `Resource` entities, resolve ownership via a naming/metadata convention, and `applyMutation({ type: 'full', ... })` each run so the catalog stays an accurate mirror rather than accumulating stale entries.

**"Integrate many extensions and templates into Backstage and build render scripts" — walk me through your approach.**
"Extensions" = frontend/backend plugins mounted via extension points (§3.2–3.3); "templates" = Scaffolder templates (§4.1); "render scripts" most likely refers to the templating step inside `fetch:template` (variable substitution into skeleton files) or custom scaffolder actions that generate code from a spec (tying back to §6's spec-driven angle — a "render script" that turns a spec/schema into boilerplate is a natural custom action, §4.2's pattern applied to codegen instead of Terraform).

**"Build a capability to run Terraform scripts" — walk me through your approach.**
Start as a custom scaffolder action for one-shot provisioning (§4.2); design in plan-before-apply, scoped credentials, and audit logging from day one (§11.2) rather than retrofitting guardrails after a first working version; graduate to a standalone backend service with persistent job state if the need becomes ongoing management rather than one-shot provisioning (§11.3).

**"Integrate JIRA Service Desk capabilities into Backstage" — walk me through your approach.**
Annotation-driven read integration first (`jira.com/project-key`, backend-proxied JSM API calls, §14.1) since it's lower-risk and immediately useful; write-path ticket creation as a follow-up, config-driven per request-type schema, properly attributed to the requesting user (§14.2).

**"Integrate Jenkins/CI-CD capabilities into Backstage" — walk me through your approach.**
Same annotation-driven, backend-proxied shape as JIRA (§13.1) — `jenkins.io/job-full-name` annotation, backend route holding the Jenkins credential, frontend tab showing build history/status via `discoveryApi`, optional trigger action gated the same way as any other self-service action that mutates shared state (§7.4, §11.2).

---

## 16. Interview Q&A Bank — Role-Specific

---

**This role is described as "act as a technical lead." What does that mean day to day on a platform team specifically, versus a product team?**
On a product team, tech-lead scope is usually bounded to one codebase and one roadmap. On a platform team building the thing every other team depends on, the scope is cross-cutting by nature — a frontend architecture decision here (how plugins compose, what state management convention is standard) becomes a constraint every other team's plugin has to work within, and a bad call has org-wide blast radius rather than team-local blast radius. That raises the bar on setting standards *early and explicitly* (typed contracts over conventions, per §9.2) rather than letting patterns emerge ad hoc across a dozen independently-developed plugins.

**"Ability to work independently across distributed, cross-functional teams" — how does that show up concretely in this role?**
Concretely: each of the five typical deliverables (ELK, templates, Terraform, JIRA, Jenkins) means working with a different team's system and, implicitly, that team's engineers — the ELK integration needs whoever owns the ELK cluster's input on entity/ownership conventions, the JIRA integration needs the ITSM/support team's input on request-type schemas. Working independently here means being able to scope and design each integration without needing a platform-team-specific spec handed down, while still pulling in the right domain owner before finalizing a design decision that affects their system.

**How would you prioritize the five typical deliverables if asked to sequence them?**
Sequence by a mix of blast radius and dependency, not just apparent complexity: the JIRA/Jenkins read-only integrations (§13, §14.1) are lower-risk, immediately valuable, and validate the annotation-driven pattern cheaply; the ELK Entity Provider (§12.2) is next since it strengthens the catalog's core value (ownership graph) that everything else builds on; the Terraform self-service capability (§11) goes last among these because it's the one with real guardrail design work (plan-review, credential scoping, audit) that shouldn't be rushed just to hit a delivery date.

**What's a mistake you'd actively guard against, given this JD's shape?**
Building five bespoke, one-off integrations that don't share a pattern. Every deliverable in this JD reduces to the same architecture — annotation on the entity, backend plugin proxying the external system's API, frontend extension mounted on the entity page — and the technical-lead value-add here is naming and enforcing that shared shape explicitly (a base `EntityContentPlugin` contract, per §9.2, and a shared "external-system-backend-plugin" scaffold) so the sixth integration six months from now is a known recipe, not a new design exercise.
