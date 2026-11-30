# AGENTS.md

`pi-opencode-go-usage` is a pi/omp extension plugin that tracks OpenCode Go usage limits
(rolling 5h / weekly / monthly) in-session.

## What it does

OpenCode Go publishes a usage endpoint that takes an OpenCode API key or the
OpenCode Console OAuth session token as a bearer credential:

```
GET https://opencode.ai/zen/go/v1/usage      header: Authorization: Bearer <api-key>
-> { usage: {
      rolling: { status, percent, resetsAt },
      weekly:  { status, percent, resetsAt },
      monthly: { status, percent, resetsAt } } }
```

The extension calls that endpoint and maps `rolling` / `weekly` / `monthly` to the
three `UsageMeter`s (`five_hour` / `calendar_week` / `product_period`), reporting
percentages and reset countdowns plus, for the monthly meter, an estimated number
of days of quota left at the average pace of the period (`daysLeftEstimate`,
derived from the percent used against the calendar month ending at `resetsAt`).
`/opencode-go --estimate off` hides that estimate.

The legacy console API is still supported as a fallback:

```
GET https://opencode.ai/console/api/go/status      header: x-org-id: wrk_…
-> { access: { meters: {
      fiveHour: { resetsAt, limitMicroCents, usedMicroCents },
      week:     { resetsAt, limitMicroCents, usedMicroCents },
      month:    { limitMicroCents, usedMicroCents } } } }
```

`parseGoStatus` auto-detects both shapes. In the legacy shape money fields are
micro-cents (1e-8 dollars); `fiveHour` and `week` carry their own `resetsAt`, while
`month` falls back to the paid period end `access.endsAt`.

## Build / test / lint

No build step: omp loads the `.ts` extension directly via its Bun-based loader.

```bash
bun test                 # run the parser/formatter/factory tests (test/parse.test.ts)
bun -e '...'             # ad-hoc probes (see examples below)
```

TypeScript is transpiled at load by omp; there is no tsc/lint pipeline. `import type { ExtensionAPI }`
from `@earendil-works/pi-coding-agent` is type-only and erased at runtime — it resolves at load time
from `~/.omp/plugins/node_modules` when omp loads the plugin.

## Layout

- `extensions/opencode-go-usage.ts` — the whole extension: fetch/parse, config persistence,
  status bar, `/opencode-go` command, periodic refresh.
- `package.json` — `omp.extensions` / `pi.extensions` manifest pointing at the extension entry.
- `test/parse.test.ts` — unit + wiring smoke tests.

## Conventions

- Single extension file; no build, no runtime deps. Bun globals (`fetch`, `setInterval`,
  `AbortController`) and `node:*` builtins only.
- Pure logic (`parseGoStatus`, `fetchUsageApiKey`, `fetchUsage`, `bar`, `countdown`,
  `daysLeftEstimate`, `consoleSessionToken`, `storedOpenCodeKey`) is exported from the
  extension module so tests import it without running the factory.
- Credentials, preferred: API key from `OPENCODE_GO_API_KEY`, `OPENCODE_API_KEY`,
  `OPENCODE_ZEN_API_KEY`, a key saved with `--connect`/`--api-key`, the OpenCode
  Console OAuth session token from `~/.local/share/opencode-console/credential.json`
  (read fresh per fetch, so Console token rotation is picked up), or
  `~/.local/share/opencode/auth.json` (`opencode-go.key` / `opencode.key`). The
  Console token outranks the auth.json keys, which can be stale after an OAuth
  sign-in. Legacy fallback: `OPENCODE_GO_WORKSPACE_ID` +
  `OPENCODE_GO_AUTH_COOKIE`. `/opencode-go --connect <api-key>` (or
  `--connect <wrk> <cookie>`) persists to `~/.omp/agent/opencode-go-usage.json`
  (mode 0600), overridable with `OPENCODE_GO_CONFIG_PATH` (the test suite uses this so
  it never writes the real file). The credential files are overridable too:
  `OPENCODE_GO_CONSOLE_CREDENTIAL_PATH`, `OPENCODE_GO_AUTH_JSON_PATH` (also pinned to
  scratch files in the tests, so the suite stays green on machines with real
  credentials). Env vars win over the saved file, so
  `--connect`/`--cookie`/`--api-key`/`--disconnect` warn when they are shadowed. The
  cookie may be a bare value (sent as `__Host-console_session=<value>`) or a full
  `name=value; name2=value2` string.
- Fetch failures are typed: `noCredentials` / `timeout` / `network` / `unauthorized` /
  `http` / `noSubscription` / `noPayload`. `unauthorized` = session expired,
  `noSubscription` = the console reports no Go plan on that workspace,
  `noPayload` = the console API changed shape.

## Testing a live fetch

```bash
bun -e 'import { fetchUsageApiKey } from "./extensions/opencode-go-usage.ts";
fetchUsageApiKey(process.env.OPENCODE_API_KEY).then(console.log, e => console.log(e.kind));'

# legacy console shape
bun -e 'import { fetchUsage } from "./extensions/opencode-go-usage.ts";
fetchUsage("<wrk_…>", "<session-cookie>").then(console.log, e => console.log(e.kind));'
```

## Install

```bash
omp plugin link /path/to/pi-opencode-go-usage   # local dev
omp plugin install github:lcostea/pi-opencode-go-usage   # from this repo
pi install npm:pi-opencode-go-usage   # published package
```

## Releasing

Bump `version` in `package.json`, commit, push, then tag that commit:

```bash
git tag v1.1.1 && git push origin v1.1.1
```

`.github/workflows/release.yml` runs the tests, refuses to publish unless the tag
equals `v<package.json version>`, and publishes to npm. It prefers npm **trusted
publishing** (OIDC, `id-token: write`; configure GitHub as the trusted publisher for
`pi-opencode-go-usage` on npmjs.com) and falls back to an `NPM_TOKEN` repository
secret when one is set. GitHub-installed copies track the repo, so they need no
npm step — `omp plugin install github:lcostea/pi-opencode-go-usage --force` refreshes
them.
