# Dev Environment Doctor

Preflight checks for local dev environments. This plugin validates environment variables, local services, and tool versions, and suggests safe fixes. It never modifies files or restarts services.

## What It Checks

- Required environment variables from common project files
- Local services (database, cache, queue) are reachable
- Tool versions match declared requirements

## Commands

- `/dev-env-doctor:doctor` — full health check summary
- `/dev-env-doctor:check_env` — validate required environment variables
- `/dev-env-doctor:check_services` — verify local service health
- `/dev-env-doctor:check_versions` — validate tool versions
- `/dev-env-doctor:suggest_fixes` — generate a prioritized fix plan

## Requirements

- Node.js (v18+ recommended)

## Installation / Usage

Run Claude Code with the local plugin directory:

```
claude --plugin-dir ./plugins/dev-env-doctor
```

Then run any command:

```
/dev-env-doctor:doctor
/dev-env-doctor:check_env
/dev-env-doctor:check_services
/dev-env-doctor:check_versions
/dev-env-doctor:suggest_fixes
```

## Example Usage

```
/dev-env-doctor:doctor
/dev-env-doctor:check_env
/dev-env-doctor:check_services
/dev-env-doctor:check_versions
/dev-env-doctor:suggest_fixes
```

## Safety

- Read-only checks
- No file modifications
- No service restarts
- Only suggestions with explicit commands

## Example Output

```
Dev Environment Doctor — WARN

Env vars: OK
	Missing: None

Services: FAIL
	Down: postgres (tcp://127.0.0.1:5432), redis (tcp://127.0.0.1:6379)

Versions: OK
	Mismatches: None
```

## License

MIT
