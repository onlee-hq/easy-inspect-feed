# EasyInspect update feed

Two JSON files the [EasyInspect](https://github.com/onlee-hq/easy-inspect) browser extension reads
to find out whether a newer version exists.

**Nothing here is written by hand.** The extension's release pipeline
(`.github/workflows/release.yml`) overwrites both files on every release. An edit made here
directly will be replaced by the next one.

| File | What it is |
|---|---|
| `latest.json` | the newest published version, its release notes, and an optional `minVersion` floor |
| `config.json` | feature flags and an optional notice |

## Why this is a separate, public repo

The extension's own repository is private, and `onlee-hq` is on GitHub's free plan, which serves
Pages only from public repositories. The feed has to be reachable by every installed copy of the
extension, so it lives here instead.

## What is deliberately not here

- **No source code.** The extension is not built from this repository.
- **No secrets, and no Actions secrets.** There is nothing here worth keeping private — that is the
  point of it being public.
- **No executable content.** Both files are data and are read as data. Manifest V3 and the browser
  stores forbid an extension fetching and running remote code, so a feed that could carry
  behaviour would be exactly the thing that is not allowed. The extension validates both documents
  against a schema and ignores anything it does not recognise.

## latest.json

```json
{
  "version": "1.6.0",
  "minVersion": "1.4.0",
  "releasedAt": "2026-12-02",
  "notes": [
    { "type": "New", "text": "Search in the Fonts panel" },
    { "type": "Fix", "text": "Faster panel opening" }
  ],
  "url": "https://github.com/onlee-hq/easy-inspect/releases/tag/v1.6.0"
}
```

`version` is required and must be one to four dot-separated integers; the document is ignored
without it. `minVersion`, when present and above the installed version, makes the extension update
at the next moment no panel is open instead of waiting for its usual daily check. A note is kept
only if its `type` is `New` or `Fix` and it has text.

## config.json

```json
{
  "flags": {},
  "notice": ""
}
```

Only boolean flags are kept. A flag that is absent is **off** — the extension never treats a
missing or unreadable value as permission to enable something.
