---
name: browser-playbook
description: >
  Automate browsers token-efficiently: prefer API/RPC calls over UI clicking,
  scoped queries over full-page snapshots, and scripted selector actions over
  ref-based clicks. Read a per-site playbook before acting and append learnings
  after. Use when planning any browser/Playwright automation task or writing a
  brief for a browser-automation worker.
license: MIT
metadata:
  author: ishmum
  version: "1.0.0"
allowed-tools:
  - Read
  - Write
  - Edit
  - ToolSearch
---

# Browser Playbook — Token-Efficient Browser Automation

Full-page accessibility snapshots dominate the token cost and latency of
LLM-driven browsing (a busy web app screen can be thousands of nodes). This
skill enforces a cost hierarchy and persists navigation knowledge per site so
the expensive exploration happens once.

## The cost hierarchy (always try in this order)

1. **API / RPC instead of the browser.** If the target app exposes an API
   (JSON-RPC, REST, GraphQL) and you have a session/key, use it for data
   reads, writes, and verification. Evidence: an Odoo data-verification task
   took 6 API tool calls vs 198 UI clicks for the equivalent import work.
2. **Scoped query instead of full snapshot.** Use `browser_run_code_unsafe`
   (or `browser_evaluate`) to return only what you need:
   - subtree: `await page.getByRole('table').ariaSnapshot()`
   - point read: `await page.locator('.oe_title h1').innerText()`
   - grep: scan `document.body.innerText` for a pattern, return matches only
   - structured scrape: map table rows to JSON
3. **Scripted selector actions instead of ref-clicks.** `browser_click` needs
   an ephemeral ref from a fresh snapshot; real Playwright code via
   `browser_run_code_unsafe` with `getByRole('button', {name: '...'})` does
   not. Chain a known-stable flow into one scripted call.
4. **URL deep-links instead of menu clicking.** Navigating by URL is one call
   and zero snapshots; each menu hop otherwise costs a snapshot.
5. **Full snapshot — last resort.** For first contact with a screen, or when
   a scripted step throws / reality diverges from the playbook.

## Steps

### 1. Read the playbook before acting

Check `.claude/playbooks/<domain>.md` in the project (e.g.
`.claude/playbooks/kingswell-stratos-capital-fzco.odoo.com.md`). If writing a
brief for a browser worker, paste the relevant playbook sections INTO the
brief — the worker must not re-discover known facts.

**Success criteria**: brief/plan contains known deep-links, selectors, and
gotchas for every screen the task touches; zero exploratory snapshots planned
for screens already in the playbook.

### 2. Execute using the cost hierarchy

Workers act per the hierarchy above. Full snapshot only on first contact or
failure. On failure of a scripted step: snapshot, recover, and note the
correction for step 3.

**Success criteria**: task done; snapshot count roughly equals number of
never-before-seen screens plus failures, not number of actions.

### 3. Append learnings to the playbook

After the run, add/update: URL deep-links, menu paths, stable selectors,
recurring dialogs and how to dismiss them, field mapping gotchas, API
endpoints/auth that worked, and quirks (with date). Correct anything the run
proved wrong. Keep entries terse — this file is pasted into briefs.

**Success criteria**: playbook diff reflects every wrong turn and discovery
from the run; no duplicate entries.

## Rules

- Never dump a full snapshot or page content into a report or brief.
- Ephemeral snapshot refs (e.g. `e123`) must never be stored in playbooks —
  only semantic selectors (role+name), URLs, and text anchors.
- Playbooks are per-project (`.claude/playbooks/`) because two instances of
  the same product can differ by version/config.
- If an API exists but auth is missing, note that in the playbook rather than
  silently falling back to UI forever.
