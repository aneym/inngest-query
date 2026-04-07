# inngest-query

Bash CLI to query [Inngest Cloud](https://www.inngest.com/) production via their REST API. Designed for AI agents and terminal workflows -- no dashboard required.

## Install

```bash
cp inngest-query ~/bin/
chmod +x ~/bin/inngest-query
export INNGEST_SIGNING_KEY="signkey-prod-..."
```

## Requirements

- `bash`, `curl`, `python3` (standard on macOS/Linux)
- Inngest signing key (from Inngest Cloud dashboard > Settings > Signing Key)
- Optional: Railway CLI for auto-fetching the key from your deployment

## Commands

```bash
inngest-query health                          # Full health summary
inngest-query runs                            # Recent completed + failed runs
inngest-query failures                        # Failed runs with error details
inngest-query active                          # In-flight runs (sent but not finished)
inngest-query events                          # All recent events
inngest-query events --name <event-name>      # Filter by event name
inngest-query events --raw                    # Full JSON output
inngest-query run <run-id>                    # Specific run detail (JSON)
inngest-query status                          # Config and last event time
```

## How It Works

Inngest's REST API at `api.inngest.com/v1/events` returns events including system events (`inngest/function.finished`, `inngest/function.failed`) that contain full run data. The CLI queries these endpoints and formats the output for quick scanning.

The `active` command cross-references sent events against finished events to find in-flight runs.

## Authentication

The signing key (used for webhook verification between Inngest and your app) also authenticates against the REST API as a bearer token.

Set via:
1. `INNGEST_SIGNING_KEY` environment variable (recommended)
2. Auto-fetch from Railway CLI (`railway variables -s <service> --json`)

## License

MIT
