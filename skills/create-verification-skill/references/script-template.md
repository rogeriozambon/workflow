# Script template

Each generated `scripts/verify-*.sh` follows this shape. `<...>` placeholders are filled from the survey (facts) and the decisions. The helpers are **stack-specific**: derive each from the repo's own mechanism (its producer, client, DB access, log location).

```bash
#!/usr/bin/env bash
# <name>: <trigger> -> <effect>.
set -euo pipefail

REPO_ROOT="$(git -C "$(dirname "${BASH_SOURCE[0]}")" rev-parse --show-toplevel)"
cd "$REPO_ROOT"

# --- surveyed facts ---
<INPUT>="<topic / endpoint / queue>"
FIXTURE="<base-fixture>"                 # one base fixture, fields templated per scenario
EVIDENCE_DIR="$REPO_ROOT/<evidence-dir>" # gitignored
APP_LOG="$EVIDENCE_DIR/app.log"
mkdir -p "$EVIDENCE_DIR"
OUT="$EVIDENCE_DIR/<name>-$(date -u +%Y%m%dT%H%M%SZ).log"

# --- helpers (stack-specific) ---
produce() { ... }        # drive the input via the repo's own mechanism (its producer, client, CLI, scheduler)
call() { ... }           # HTTP only: curl -s -w '\nHTTP %{http_code}\n' ...
poll_db() { ... }        # poll a DB row/condition up to N seconds
db_absent() { ... }      # one-shot DB check, run once the log proves processing finished
poll_log() { ... }       # poll the app log for a regex (makes skips assertable)
consume_topic() { ... }  # depth A: consume the produced topic, find the ID, check the payload

{
  echo "# <name> verification — $(date -u +%FT%TZ)"

  echo "## S1 <success scenario>"
  ID="$(<generate-unique-id>)"
  BODY="$(jq -c --arg id "$ID" '.<id-field> = $id' "$FIXTURE")"   # or the repo's templating tool
  produce "$ID" "$BODY"
  poll_db "<query>" '<regex>' && echo "S1 effect OK" || echo "S1 FAIL: no effect"

  echo "## F1 <failure/skip scenario>"
  ID="$(<generate-unique-id>)"
  BODY="$(jq -c --arg id "$ID" '.<id-field> = $id | .<trigger-field> = "<magic-value>"' "$FIXTURE")"
  produce "$ID" "$BODY"
  poll_log "<debug-log-regex>" && echo "F1 logged" || echo "F1 FAIL: not logged"
  db_absent "<query>" && echo "F1 no effect OK" || echo "F1 FAIL: unexpected effect"

  echo "# Done"
} | tee "$OUT"

printf '\nEvidence: %s\n' "$OUT"
```

## Scenario blocks

- **Naming**: title each block by the condition it sets up (`F2 downstream returns 400`), scenario-first.
- **Success**: unique ID + templated valid fields → assert the effect (DB row, produced payload, response status).
- **Chained flow**: drive the first trigger once and assert the effect at each entry point in order, so a `FAIL` names the hop that broke.
- **Failure/skip**: fixed magic value or templated invalid field → assert what the confirmed failure contract names.
- **Depth A**: `consume_topic` checks each produced message as the confirmed depth-A decision names.
- **Determinism**: pre-clean the rows the run owns; unique ID on success, fixed magic value on failure; every scenario templates its fields from the one base fixture.
- **Verdict**: every assertion echoes `<scenario> FAIL: <reason>` on failure; the proof run reads that token.
