# ServiceNow App Development Backup

Public backup repository for **ServiceNow App Development Program** applications, XML Update Sets, Studio Source Control branches, scripting practice, and architecture notes so no build is lost to PDI hibernation.

## Recommended Structure
* **Studio Source Control (Scoped Apps):** Link each scoped application from **ServiceNow Studio → Source Control → Link to Source Control** onto its own dedicated branch (e.g., `app/<scoped-app-name>`). Never overwrite `main` directly from Studio if keeping multiple apps in one repo—or use one branch per scoped app.
* `update-sets/` — Exported `.xml` Update Sets backed up manually from your PDI before instance resets/hibernation.
* `scripts/` — Reusable `Script Include`, `GlideAjax` (`AbstractAjaxProcessor`), `Business Rule`, `GlideAggregate`, `RESTMessageV2`, Scripted REST API, and Background Script drills.
* `architecture-notes/` — 5-Pillar **"Present & Defend"** design write-ups (Problem, Data Model/CSDM, Automation & Scripting, Security/ACLs, Experience).

## Quick Workflow Before Ending a PDI Session
1. Commit changes via **Studio → Source Control → Commit Changes** (or export local Update Sets to XML in `update-sets/`).
2. Copy any reusable server/client script patterns into `scripts/`.
3. Push before your PDI hibernates!