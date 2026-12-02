---
name: verify
description: Exercise a user flow through the running product and record what happened. Use when verifying a change, reproducing a bug, or creating or updating a repo's feature map.
---

# Verify

## Choose a flow

Read the work item, diff, and repo's verification guide. Identify who uses the feature, how they reach it, and what they should see or be able to do afterward. Include a failure or recovery path when the change could break it. For a bug, replay the same steps before and after the fix when practical.

## Exercise the product

Use the repo's launch instructions and fixtures. Start from known data in an isolated workspace or session. Confirm the app is usable before driving it. Follow the user across surfaces when the flow does.

- **CLI.** Invoke the public command as a separate process. Check the exit status and relevant output, then inspect the effect. For an export, open the written file and check its contents. For a rejected overwrite, check that the original file still has its original contents.
- **Browser.** Run the relevant browser test. To explore an unmapped path with Playwright, use `playwright-cli` if available. Open the app, take a snapshot, interact with the named controls, and inspect the result. For lasting regression coverage, use the repo's test suite. In Playwright Test, locate controls by role or label, await assertions on visible outcomes, and retain a trace on failure.

Choose an observation that would catch the defect. If a save must persist, reopen the item and read back its value. Use fixtures for external services when needed and keep the changed application path real. Clean up the processes and data you created while preserving evidence needed to diagnose a failure.

## Keep the feature map replayable

Use the app's existing verification guide. If it has none, start `docs/flows.md` with the journey you exercised. Give each flow a linkable heading describing a user goal. Under it, record:

- **Starting state** — launch command, fixture, role, or other prerequisite needed to reach the feature.
- **User path** — commands or UI actions in the order a user takes them.
- **Expected result** — the observable consequence, including what should survive a reload, retry, or failure when relevant.
- **Replay** — the exact command and named test, or the manual steps when there is no automated test.

Keep selectors and assertions in the test. Update the entry when the path or intended result changes. If the product contradicts the expected behavior, report the discrepancy and preserve the expectation until the intended behavior is settled.

## Report the run

For each affected flow, record the revision, replay command or steps, and what you observed. Identify anything that failed or could not be run and why. Put run-specific output and trace links in the review or handoff so the map stays useful across revisions.
