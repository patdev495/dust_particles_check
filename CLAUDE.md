## Agent skills

### Issue tracker

Issues and PRDs are tracked on GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

Using standard triage labels mapping to roles like `needs-triage` and `ready-for-agent`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout with a single `CONTEXT.md` and ADRs under `docs/adr/`. See `docs/agents/domain.md`.

## Execution Commands

Always run Python commands via `uv`.

- **Run UI Application**: `uv run python app.py`
- **Run Training**: `uv run python train.py`
- **Run Camera Test**: `uv run python camera.py`
- **Initialize Product Database**: `uv run python dump_pickle.py`

## Code Style & Guidelines

- **Architecture**: Separate business logic (`src/modules`) from UI controllers (`src/controllers`) and UI views (`src/views`).
- **Python**: Use Python type hints wherever possible.
- **Logging**: Use console and file loggers configured in `src/modules/Loggers.py` for logging operation history.
- **Environment**: Do not use `pip` or standard `python`. Use `uv` exclusively.
- **Formatting**: Adhere to PEP 8 standard.

