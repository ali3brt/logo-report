# log-report

Fixed Terminal-Bench 2 (Harbor) task for the Dynamo assessment.

## Layout

- `task.toml` — Harbor task config
- `instruction.md` — agent instructions + success criteria
- `environment/` — Dockerfile + `access.log`
- `tests/` — verifier (`test.sh`, `test_outputs.py`)
- `solution/` — oracle reference solution

## Verify locally

```bash
harbor run -p . -a oracle
harbor run -p . --agent nop
```
