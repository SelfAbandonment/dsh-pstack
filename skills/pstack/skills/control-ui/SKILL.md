---
name: control-ui
description: "Drive a real UI the way a user does: Playwright actions, DOM and visual assertions, screenshots. Use when a change must be proven on the real surface."
disable-model-invocation: true
---

# control-ui

Prove behavior on the real interface instead of reading the code and hoping.

## Procedure

1. Identify the surface: an HTTP(S) URL, an Electron app (executable plus app path), or a local file page. Prefer an instance that is already running; otherwise launch headless.
2. Drive it with Playwright from `pwsh`:

   ```powershell
   python -c "from playwright.sync_api import sync_playwright
   with sync_playwright() as p:
       b=p.chromium.launch(headless=True); pg=b.new_page()
       pg.goto('URL', wait_until='networkidle'); ..."
   ```

   Use a realistic user agent and viewport. Wait for the state you need, not a fixed sleep.
3. Assert what the user observes: visible text, selector state, request/response, or a screenshot diff. Save screenshots under the workspace.
4. If the REA MCP is mounted, prefer its browser tools: `list_browser_targets`, `capture_browser_scenario`, `capture_web_screenshot`, `inspect_web_page`.
5. Restore state you changed: cart contents, account session, form draft, window size.
6. Report: URL or app path, exact actions, assertions with results, artifact paths, and what stayed unverified.

## Never

Submit payments, delete data, or message third parties from a test run.
