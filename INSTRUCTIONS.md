# Smoke test task

End-to-end verification target for Sub-Project B (orchestration layer).
The task is intentionally tiny — purpose is to prove the full pipeline
runs, not to do real work.

## Do

1. Print exactly one line to stdout:

       smoke-test-ok

2. Exit cleanly.

## Don't

- Modify any files in this repo.
- Make git commits.
- Call webhooks. The spawn script's initial prompt asks you to
  self-report `agent_done` via the configured webhook — this
  INSTRUCTIONS.md overrides that for the smoke test.
- Open additional network connections.
- Search the web or fetch URLs.

The orchestrator records stdout to `.orchestrator/session.log`. A
passing run captures `smoke-test-ok` followed by a clean exit.
