# log-report — fixed Harbor / Terminal-Bench task

A small software-engineering task: parse an Apache-style access log at `/app/access.log`
into a JSON summary at `/app/report.json` with `total_requests`, `unique_ips`, and `top_path`.

This repo is the **repaired** version of a deliberately broken task. Summary of what was
fixed, by axis:

- **Format (`task.toml`)** — `artifacts` was the string `"/app/out.json"` (wrong type, wrong
  file). Now `artifacts = ["/app/report.json"]` (TOML array, the file actually produced).
  Removed `author_name`/`author_email`; filled the three `[metadata]` explanation fields.
  `[verifier].environment_mode = "separate"` retained.
- **Environment (`environment/Dockerfile`)** — base image was `python:latest` (unpinned) and it
  `COPY`'d the reference solution (`solution_hint.py`) into the agent image. Now pinned to
  `python:3.13-slim-bookworm`; `solution_hint.py` removed from the build context. Only
  `access.log` is seeded into `/app`.
- **Verifier (`tests/`)** — `test_output.py` only checked the output file existed and was
  non-empty (gameable). It now parses the JSON and asserts the exact keys and values, one test
  per `instruction.md` criterion. `test.sh` wrote the reward to `/app/reward.txt` and produced
  no `ctrf.json`; it now writes `reward.txt` + `ctrf.json` to `/logs/verifier/` (pinned
  pytest + pytest-json-ctrf via `uvx`).
- **Instruction (`instruction.md`)** — was vague prose with no output path, format, or success
  criteria. Now states `/app/report.json`, the exact object schema, four numbered success
  criteria that map 1:1 to the tests, the canary at the top, and the `You have 120 seconds…`
  line in sync with `[agent].timeout_sec`.

## Verification (run from the repo root)

```bash
harbor run -p . -a oracle    # reward 1.0  (4/4 tests pass)
harbor run -p . --agent nop  # reward 0.0  (0/4 tests pass)
```

Locally verified: oracle → reward 1, nop → reward 0, and a wrong solution (off-by-one on
`total_requests`) → reward 0 with only `test_total_requests` failing. The agent image contains
no solution or test files (`/app` holds only `access.log`).

Ground truth for the shipped log: `total_requests = 6`, `unique_ips = 3`, `top_path = /index.html`.
