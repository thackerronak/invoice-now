# OpenSpec Hands-On Runbook: Spec-Driven Development with Invoice Now

A complete guide to learning and practicing **OpenSpec (AI-Native Spec-Driven Development)** on a real-world codebase using **Antigravity**.

---

## 1. Project Context & Overview

### What is Invoice Now?
**Invoice Now** is a modern, privacy-first, client-side invoice generator web application:
- **Tech Stack:** React 19 + Vite 8 + Tailwind CSS v4.
- **Client-Only Architecture:** Everything runs 100% inside the user's browser. There is no backend server, no database, no user accounts, and zero telemetry.
- **Core Capabilities:** Live WYSIWYG invoice editing, 5 curated templates, custom branding & watermarks, multi-workspace directory (up to 25 invoices via LocalStorage / IndexedDB), instant JSON backup/import, PDF/PNG export engines, and dynamic payment QR codes (UPI / URL).

### Setup OpenSpec on this Repository
In this walkthrough, we adopt OpenSpec from a **clean slate**:
- The repository begins with **zero existing specifications** (`openspec/specs/` is initially empty).
- Through the exercises, you will experience how a formal spec library is **born and maintained** through real feature development.
- You will separate **intent & planning** (`openspec/changes/`) from **implementation** (`src/`) and **living system truth** (`openspec/specs/`).

---

## 2. Prerequisites & Global Tooling Setup

Ensure you have the required development environment installed before beginning.

### 2a. System Requirements
- **Node.js:** `v20.19.0` or later (LTS recommended) — check with `node --version`
- **Git:** Installed and configured
- **Antigravity 2:** [antigravity-2](https://antigravity.google/product/antigravity-2)

### 2b. Install OpenSpec CLI ⚠️
> [!WARNING]
> There is a placeholder package named `openspec` on npm. **Do NOT install `openspec`**.  
> The official CLI package is **`@fission-ai/openspec`**.

Run the following command to install the OpenSpec CLI globally:

```bash
npm install -g @fission-ai/openspec
```

Verify your installation:

```bash
openspec --version
```
*(Expected: version `1.10.0` or newer)*

### 2c. Configure OpenSpec Workflow Profile
Configure OpenSpec with the full workflow profile (`new`, `continue`, `ff`, `propose`, `update`, `apply`, `verify`, `sync`, `archive`):

```bash
openspec config profile
```

---

## 3. Project Setup & OpenSpec Initialization

Follow these steps to set up the project locally and initialize OpenSpec.

### Step 1: Clone Repository & Switch Branch

```bash
git clone https://github.com/thackerronak/invoice-now.git
cd invoice-now
git switch openspec
```

### Step 2: Install Dependencies & Verify App

Install the dependencies:
```bash
npm ci
```

Start the Vite development server:
```bash
npm run dev
```
Open `http://localhost:5173` in your browser to verify that Invoice Now loads and runs correctly. Once verified, you can leave it running or stop it.

---

### Step 3: Initialize OpenSpec for Antigravity

Navigate to the project root and run the initialization command configured for Antigravity:

```bash
cd invoice-now
openspec init --tools antigravity
```

This command creates the following structure in your repository:
- `openspec/` — The root directory for specs (`openspec/specs/`) and active change proposals (`openspec/changes/`).
- `openspec/config.yaml` — OpenSpec configuration file.
- `.agent/workflows/` — Antigravity workflow definitions for slash commands (`/opsx-*`).
- `.agent/skills/` — Antigravity skill definitions (`openspec-*`).

---

### Step 4: Create `AGENTS.md` and Configure `openspec/config.yaml`

`AGENTS.md` provides Antigravity with essential project context, architecture rules, tech stack constraints, and OpenSpec behavioral instructions.

You can create `AGENTS.md` and update `openspec/config.yaml` by using this prompt in the Antigravity chat:

```
Inspect this repository's tech stack (React 19, Vite 8, Tailwind CSS v4, custom hooks, components, client-side only architecture) and create a concise AGENTS.md file in the root defining architecture guidelines. Then update openspec/config.yaml according to its schema format by configuring the `context` (referencing AGENTS.md and tech stack), per-artifact and `rules` guidance.
```

---

### Step 5: Verify Clean Baseline State

Run `openspec list` to confirm that OpenSpec is initialized with a clean state:

```bash
openspec list
```
*(Expected output: `No active changes found.`)*

---

## 4. OpenSpec Command Catalog

OpenSpec workflows are driven by **Slash commands** (in AI chat) and validated by **OpenSpec CLI commands** (in terminal):

### 4a. Slash Commands (AI Agent Workflows in Chat)

| Stage | Slash Command | Description & AI Behavior | Modifies Code? |
|---|---|---|---|
| **Think** | `/opsx-explore` | Interactive brainstorming to explore ideas and clarify requirements before creating a change. | ❌ No |
| **Start** | `/opsx-new <description>` | Scaffolds a new change directory in `openspec/changes/` and captures initial intent. | ❌ No |
| **Build** | `/opsx-continue <change>` | Generates the next single planning artifact sequentially (`proposal` → `design` → `specs` → `tasks`). | ❌ No |
| **Build** | `/opsx-ff <change> <desc>` | **Fast-Forward**: Generates all remaining planning artifacts in a single step. | ❌ No |
| **Build** | `/opsx-propose <desc>` | Creates a change and drafts all artifacts directly from a description in one shot. | ❌ No |
| **Refine** | `/opsx-update <change> <inst>` | Revises existing planning artifacts (design, specs, tasks) keeping them coherent. | ❌ No |
| **Do** | `/opsx-apply <change>` | **Implements the change**: writes code in `src/` and marks completed items in `tasks.md`. | ✅ **Yes** |
| **Verify** | `/opsx-verify <change>` | Verifies that code implementation adheres to the planned specification. | ❌ No |
| **Close** | `/opsx-archive <change>` | Merges spec deltas into `openspec/specs/` and archives the completed change. | ❌ No |

### 4b. OpenSpec CLI Commands (Terminal Tools)

| Command | Usage / Purpose |
|---|---|
| `openspec list` | List all active change proposals and their current progress. |
| `openspec list --specs` | List all permanent living specifications in `openspec/specs/`. |
| `openspec status --change <name>` | Display artifact completion status and blockers for a specific change. |
| `openspec validate <name> --strict` | Validate that spec deltas and artifacts are strictly well-formed. |
| `openspec show <name>` | Render the proposal, spec deltas, and task list for a change. |
| `openspec archive <name>` | Archive a completed change and fold its delta into central living specs. |
| `openspec view` | Launch an interactive local browser dashboard to view specs and changes. |
| `openspec instructions <artifact> --change <name>` | Print enriched instructions for creating a specific artifact or applying tasks. |

---

## 5. Hands-on Exercise 1: Step-by-Step Controlled Workflow (`add-line-item-duplicate`)

In this exercise, you will add a **"Duplicate Line Item"** action to each row in the invoice items table using the controlled step-by-step workflow (`new` → `continue` → `continue` → `continue` → `continue` → `update` → `apply`).

### Feature Context
The items table currently allows adding and deleting line items (`src/hooks/useInvoiceEditor.js`, `src/components/InvoiceItemsTable/DesktopItemsView.jsx`), but does not have a row duplicate feature.

---

### Step 1 — Scaffold Intent (`/opsx-new`)
In the **Antigravity chat**, paste the following command:

```
/opsx-new Add a "Duplicate line item" action to the invoice items table. Each row gets a Duplicate button next to the Delete (trash) button, in both the desktop table (DesktopItemsView) and the mobile card view (MobileItemsView). Clicking it inserts a copy of that row's values (name, description, qty, price, taxRate, discount) as a brand-new line item — visible in the list view with a "Line item duplicated" toast notification — while the original remains untouched. This is a new invoice-line-items capability.
```

Inspect the state in your terminal:
```bash
openspec list
ls openspec/changes/add-line-item-duplicate
```
*(Notice that `openspec/changes/add-line-item-duplicate/` has been created, with 0 artifacts written yet).*

---

### Steps 2 to 5 — Step-by-Step Artifact Generation (`/opsx-continue`)

Run each command one by one in the **Antigravity chat**, reviewing each artifact as it is generated:

1. **Draft Proposal:**
   ```
   /opsx-continue add-line-item-duplicate
   ```
   *(Creates `openspec/changes/add-line-item-duplicate/proposal.md`)*

2. **Draft Design:**
   ```
   /opsx-continue add-line-item-duplicate
   ```
   *(Creates `openspec/changes/add-line-item-duplicate/design.md`)*

3. **Draft Spec Delta:**
   ```
   /opsx-continue add-line-item-duplicate
   ```
   *(Creates `openspec/changes/add-line-item-duplicate/specs/invoice-line-items/spec.md`)*

4. **Draft Tasks:**
   ```
   /opsx-continue add-line-item-duplicate
   ```
   *(Creates `openspec/changes/add-line-item-duplicate/tasks.md`)*

---

### Step 6 — Validate Spec Artifacts (Terminal)

Check the validity of your spec delta in your terminal:

```bash
openspec validate add-line-item-duplicate --strict
```
*(Expected output: `✓ Validation passed`)*

Check `git status`:
```bash
git status --short
```
*(Notice: Only `openspec/` files have been modified. Zero application code has been touched).*

---

### Step 7 — Revise the Plan Without Touching Code (`/opsx-update`)

To demonstrate design iteration before writing code, ask Antigravity to adjust the insertion behavior:

In the **Antigravity chat**, paste:
```
/opsx-update add-line-item-duplicate — change the design so the duplicated row is inserted immediately AFTER the original (splice at index+1) instead of appended to the end of the list, and reconcile the tasks with that decision.
```

Antigravity will update `design.md` and `tasks.md` to align with the new requirement without touching any source code in `src/`.

---

### Step 8 — Implement into Code (`/opsx-apply`)

Now trigger code generation from the approved plan.

In the **Antigravity chat**, paste:
```
/opsx-apply add-line-item-duplicate
```

---

### Step 9 — Verify Changes

In your terminal, check the modified source files:
```bash
git status --short
git diff --stat
```

Test the feature in your browser (`npm run dev`):
1. Navigate to the line items table.
2. Click the **Duplicate** button on any item.
3. Confirm that a copy is inserted immediately after the original item and a toast notification is displayed.

---

## 6. Hands-on Exercise 2: Fast-Forward Workflow (`add-invoice-csv-export`)

In this exercise, you will add a **"Download CSV"** option to the `ExportMenu` using the **fast-forward (`/opsx-ff`)** workflow, which creates all planning artifacts in a single step.

### Feature Context
The export menu (`src/components/ExportMenu/ExportMenu.jsx`) currently supports PDF and PNG exports. We want to add CSV export capabilities (`invoice-export` capability).

---

### Step 1 — One-Shot Artifact Generation (`/opsx-ff`)

In the **Antigravity chat**, paste the following command:

```
/opsx-ff add-invoice-csv-export Add a "Download CSV" option to the invoice ExportMenu, next to Download PDF and Download PNG. It exports the current invoice's line items (name, description, qty, price, computed line amount) as a .csv file downloaded client-side, matching how PDF/PNG export are wired through App.jsx action handlers. This is a new invoice-export capability.
```

---

### Step 2 — Inspect & Validate All Generated Artifacts

In your terminal, verify that all artifacts (`proposal.md`, `design.md`, `specs/`, `tasks.md`) were generated at once:

```bash
openspec list
openspec validate add-invoice-csv-export --strict
ls openspec/changes/add-invoice-csv-export
```

---

### Step 3 — Implement into Code (`/opsx-apply`)

In the **Antigravity chat**, paste:

```
/opsx-apply add-invoice-csv-export
```

Antigravity will implement the CSV export logic in `src/utils/` and wire the action button in `ExportMenu.jsx` and `App.jsx`.

---

### Step 4 — Verify CSV Export
1. In the browser, click the **Export** menu in the top bar.
2. Click **Download CSV**.
3. Verify that a `.csv` file containing the invoice line items downloads successfully.

---

## 7. Closing the Loop: Archiving & Spec Library Birth

Now that both changes are implemented and verified, archive them to promote their spec deltas into the permanent specification library.

### Step 1 — Archive Completed Changes (Terminal)

Run the archive commands in your terminal:

```bash
openspec archive add-line-item-duplicate
openspec archive add-invoice-csv-export
```

---

### Step 2 — Inspect the Born Living Specifications

Inspect the `openspec/specs/` directory:

```bash
openspec list --specs
ls openspec/specs/
```

You will see:
- `openspec/specs/invoice-line-items/spec.md` — Formal living specification for invoice line item behaviors.
- `openspec/specs/invoice-export/spec.md` — Formal living specification for invoice export capabilities.

Open either file to inspect the canonical requirements:
```bash
cat openspec/specs/invoice-line-items/spec.md
```

> **The Big Payoff:** The spec library that started empty is now populated with formal, living specifications representing the true behavior of your application. Any future feature requests for these capabilities will automatically build upon these specs!

---

## 8. Quick Reference Cheat Sheet

### Terminal CLI Commands
```bash
openspec list                                  # List all active changes and progress
openspec list --specs                          # List all permanent living specs
openspec validate <change-name> --strict       # Validate change artifacts and spec delta
openspec change show <change-name>             # Render proposal, specs, and tasks
openspec archive <change-name>                 # Merge delta into specs/ and archive change
```

### Antigravity Slash Commands
```
/opsx-new <description>                        # Scaffold new change proposal
/opsx-continue <change-name>                   # Generate next artifact sequentially
/opsx-ff <change-name> <description>           # Fast-forward all artifacts in one shot
/opsx-update <change-name> <instructions>      # Update planning artifacts without touching code
/opsx-apply <change-name>                      # Implement tasks into application source code
/opsx-verify <change-name>                     # Verify code implementation against spec
```
