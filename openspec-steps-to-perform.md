# OpenSpec Meetup Demo 


## 1. What this repo is

- **Invoice Now** — a privacy-first, client-side **invoice generator** (React 19 + Vite 8 +
  Tailwind v4). Everything runs in the browser: live WYSIWYG editing, 5 templates, custom branding
  and watermarks, multi-workspace (up to 25 invoices), PDF/PNG export, payment QR codes, and full
  JSON backup/import. No backend, no account, data never leaves the device. See `README.md`.
- **It is NOT yet spec-driven.** That is deliberate for *this* demo: we adopt OpenSpec live and
  watch the spec library get **born**.
  - There are **no existing specs** and **no archived changes** — `openspec/specs/` starts empty and
    the demo populates it.
  - `openspec init --tools antigravity` (a prerequisite, §2) creates the `openspec/` scaffold, `config.yaml`, and the
    `/opsx:*` commands + skills for the installed CLI.
- **Demo branch:** the repo already has a clean local `openspec` branch (identical to `main`). Do all
  demo work there. (If you prefer a purpose-named branch, `git switch -c demo/meetup-openspec-demo`
  off `openspec` also works.)

---

## 2. Prerequisites (do these BEFORE the talk)

### 2a. Install the correct CLI ⚠️
There is a **squatted placeholder** package on npm called `openspec` (`openspec@0.0.0`, empty, no
binary). **Do not install it.** The real tool is:

```bash
npm install -g @fission-ai/openspec
openspec --version          # note the version (1.6.0 or newer)
openspec config profile     # expanded: new / continue / ff / verify
```

### 2b. Initialize OpenSpec in this repo ⚠️
Unlike the previous demo repo, **nothing is scaffolded here yet**. `openspec init` creates the
`openspec/` structure and generates the `/opsx:*` commands + skills for the installed CLI. It is
**interactive** (asks which AI tool you use — pick **Antigravity** or run `openspec init --tools antigravity`), so run it during prep, not on stage:

```bash
openspec init --tools antigravity   # scaffolds openspec/ + config.yaml + .agent/workflows/* + .agent/skills/*
git status --short                  # review what it added (.agent/ workflows and skills)
openspec list                       # expect: "No active changes found." (clean slate)
```

Then in the Antigravity prompt, type `/opsx` and confirm the workflow commands and skills appear — you need
`opsx-new`, `opsx-continue`, `opsx-ff`, `opsx-update`, `opsx-apply`, `opsx-archive` at minimum.

---

## 3. The OpenSpec command catalog

Each has a **skill** (`openspec-*`, model-invoked) and an **`/opsx:*`** slash command (you-invoked).

| Stage | Command | What it does |
|---|---|---|
| Think | `/opsx:explore` | Thinking partner — clarify requirements before/during a change. No files written. |
| Start | `/opsx:new` | Scaffold a new empty change + capture intent, then stop. |
| Build | `/opsx:continue` | Create the **next single** artifact, then stop (review-as-you-go). |
| Build | `/opsx:ff` | **Fast-forward** — create **all** remaining artifacts in one go. |
| Build | `/opsx:propose` | Describe → get the **complete** artifact set in one step (one-shot, from a description). |
| Build | `/opsx:update` | Revise a change's **existing** artifacts, keep them coherent. **Never edits code.** |
| Do | `/opsx:apply` | Implement the tasks — write real code, tick off `tasks.md`. |
| Check | `/opsx:verify` | Verify the implementation matches the artifacts before archiving. |
| Promote | `/opsx:sync` | Fold the delta into main specs **without** archiving the change. |
| Close | `/opsx:archive` | Merge delta into `specs/` **and** move the change to `archive/`. |
| Close | `/opsx:bulk-archive` | Archive several completed changes at once. |
| Meta | `/opsx:onboard` | Guided walk-through of a full cycle with narration (a built-in demo mode). |

**Mental model:** `continue` = one step forward · `ff`/`propose` = run to apply-ready in one shot ·
`update` = refine the existing plan (no code) · `apply` = carry the plan into code.


---

## 4. The demo runbook

Two real changes. **Change A** shows the controlled path (`new → continue → update → apply`);
**Change B** shows `ff` as the one-command shortcut (great slow-vs-fast contrast). They touch
**different capabilities and different files**, so they stay independent.

> Note: `ff` refuses to run on a change that already exists, so it needs its own fresh name — that's
> why B is a separate change, not a re-run of A.

### Segment 1 — controlled path on `add-line-item-duplicate`
A **Duplicate** action on each invoice line-item row (genuine gap: the items table has Add and
Delete — `src/hooks/useInvoiceEditor.js:149-165`, the row action column in
`src/components/InvoiceItemsTable/DesktopItemsView.jsx:187` — but **no duplicate for line items**.
Note: workspaces *can* be duplicated; individual line items cannot.)

**Step 1 — scaffold + capture intent** (Antigravity prompt, paste-ready):

```
/opsx-new Add a "Duplicate line item" action to the invoice items table. Each row gets a Duplicate button next to the Delete (trash) button, in both the desktop table (DesktopItemsView) and the mobile card view (MobileItemsView). Clicking it inserts a copy of that row's values (name, description, qty, price, taxRate, discount) as a brand-new line item immediately after the target row (splice at index+1) — visible in the list view with a "Line item duplicated" toast notification — while the original remains untouched. This is a new invoice-line-items capability.
```

> **Note on `/opsx-new` behavior:** `/opsx-new` creates the change folder (`openspec/changes/duplicate-line-item/`), sets up the change context, and outputs the instructions/template for the `proposal.md` artifact — but intentionally does **NOT** write `proposal.md` yet (0 artifacts complete). `proposal.md` is drafted in Step 2.

Show state (terminal):

```bash
openspec list                                  # duplicate-line-item: 0 artifacts
ls openspec/changes/duplicate-line-item        # just the scaffold directory
```

**Step 2 — proposal:** `/opsx-continue` (drafts `proposal.md`)
**Step 3 — design:** `/opsx-continue` (drafts `design.md`)
**Step 4 — specs:** `/opsx-continue` (drafts `specs/invoice-line-items/spec.md`)
**Step 5 — tasks:** `/opsx-continue` (drafts `tasks.md`)

Payoff moment (terminal):

```bash
openspec validate add-line-item-duplicate --strict   # ✓ well-formed spec delta
git status --short                                    # only openspec/ files — ZERO app code yet
```

Open `openspec/changes/add-line-item-duplicate/specs/invoice-line-items/spec.md` and show the
`## ADDED Requirements` delta — **this is the core idea.** Because `specs/` is still empty, point out
that this delta is the *first formal description* of how line items behave — the spec library is
being written for the first time. (After archive in the finale, this becomes the live spec.)

**Step 5 — revise the plan, no code** (`update`, paste-ready):

```
/opsx:update add-line-item-duplicate — change the design so the duplicated row is inserted immediately AFTER the original (splice at index+1) instead of appended to the end of the list, and reconcile the tasks with that decision.
```

Talking point: revises design + tasks together, keeps them coherent, touches no source code.

**Step 6 — implement into real code** (`apply`): `/opsx:apply add-line-item-duplicate`

**Verify by reverting, not by running tests** (fast + reliable on stage):

```bash
git status --short          # show the real source files apply just changed (src/hooks, src/components/InvoiceItemsTable, Icons)
git diff --stat             # the implementation diff
# to undo the code (keep the OpenSpec artifacts, or drop everything — see §5):
git restore src/            # reverts only the applied source changes
```

> Rationale: a live `npm test` run is slower and noisier on stage. Showing the concrete diff that
> `apply` produced — then reverting it with git — proves the plan turned into code without risking a
> red test run. (If you *want* to run tests: `npx vitest run src/hooks/useInvoiceEditor.test.js src/components/InvoiceItemsTable`.)

### Segment 2 — fast-forward on `add-invoice-csv-export`
A **Download CSV** option in the export menu that exports the current invoice's line items as a CSV
file. Genuine gap: `src/components/ExportMenu/ExportMenu.jsx` offers only PDF and PNG, and
`src/utils/pdfExportEngine.js` has no CSV path. This deliberately touches a **different capability**
(`invoice-export`) and **different files** than Segment 1 — a nice way to show OpenSpec spanning more
than one capability.

**Step 7 — one command, all artifacts** (Antigravity prompt, paste-ready):

```
/opsx-ff add-invoice-csv-export Add a "Download CSV" option to the invoice ExportMenu, next to Download PDF and Download PNG. It exports the current invoice's line items (name, description, qty, price, computed line amount) as a .csv file downloaded client-side, matching how PDF/PNG export are wired through App.jsx action handlers. This is a new invoice-export capability.
```

Show state (terminal):

```bash
openspec list                                    # both changes now visible
openspec validate add-invoice-csv-export --strict # ✓ full artifact set from ONE command
ls openspec/changes/add-invoice-csv-export        # proposal + design + tasks + spec delta
```

Talking point: Segment 1 took several `continue`s so you could review each artifact; `ff` produced
the same set in one command. Same destination, different pacing.

### Optional finale — close the loop (`archive`)

```bash
openspec archive add-line-item-duplicate    # folds the delta into openspec/specs/, moves change to archive/
```

Then show that `openspec/specs/invoice-line-items/spec.md` **now exists** — the spec library that
was empty at the start of the talk now has its first capability, promoted straight from the change
you just built. That "empty → first spec" moment is the strongest close for a fresh-adoption demo.

---

## 5. Gotchas (things that bite on stage)

- **Wrong npm package:** `openspec` ≠ the tool. Install `@fission-ai/openspec`.
- **OpenSpec not initialized:** this repo has no `openspec/` and no opsx commands until you run
  `openspec init` (§2b). Nothing works before that. `init` is interactive — do it during prep.
- **Empty specs at the start:** `openspec/specs/` is empty until you `archive` (or `sync`) a change.
  That's expected here — lean into it as the "spec library being born" story.
- **`ff` on an existing change:** it refuses and tells you to `continue`. Give `ff` a fresh name.
- **`update` never edits code:** it only revises planning artifacts; it points you to `apply` for code.
- **Intent enters at `new`/`ff`/`propose`:** `continue` drafts from the description you gave earlier.
- **Stores are machine-local:** a store registration lives on the box; not needed here (repo-local).
- **Prefer git-revert over tests** to prove/reset `apply` live (§4 Step 6, §5). Source lives under
  `src/` (this is a single-package app, not a monorepo — there is no `apps/`).

---

## 7. Quick reference — verify state anytime

```bash
openspec list                                  # active changes + progress
openspec validate <change> --strict            # is the spec delta well-formed?
openspec change show <change>                  # rendered proposal + tasks
ls openspec/changes/<change>                   # artifact files on disk
git status --short                             # what changed on disk
```
