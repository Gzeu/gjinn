# CI audit — gjinn

Last detected failure: build: > echo "Error: no test specified" && exit 1

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (JavaScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
