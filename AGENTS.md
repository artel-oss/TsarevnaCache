# AGENTS.md — Artel TsarevnaCache

Follow all shared organization rules in **[artel-oss/.github/ECOSYSTEM_RULES.md](https://github.com/artel-oss/.github/blob/main/ECOSYSTEM_RULES.md)**.

## Project Identity
- Display name: `Artel TsarevnaCache`
- Registry id: `tsarevna-cache`
- License: Apache-2.0 (+ `NOTICE`)

## Build
- `./mvnw clean package`

## Release Contract Notes
- Tag strictly as SemVer `vX.Y.Z`.
- Always include meaningful Release Notes (never empty).
- Migrate legacy asset names to <id>-<version>-<os>-<arch>.<zip|tar.gz>, add *.sha256, jpackage, and artel-manifest.json.
