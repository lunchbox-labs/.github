# npm package conventions

- Check changes to exports, included files or build output against the packed package where the repository has packed-package tests, not only against the source.
- Publish only from the release workflow, as the [release conventions](releases.md) describe. A stable release is a `v`-prefixed tag, created by that workflow, matching the version in `package.json`.
- Do not bump the version for documentation-only changes unless the repository's release convention requires it.
- In CI, cache `node_modules` as the [workflow conventions](workflows.md#keeping-checks-fast) describe, not only npm's download cache: native modules such as node-pty compile from source on Linux, so `npm ci` stays slow even with a warm download cache.
- `npm run check` is the local aggregate. CI may run its parts separately so that platform-independent checks run once.
