# dsh-farm-roster-android-re

Android artifact, static, native, dynamic, transport and authentication presets.

This roster pack owns the `android-re` agent family. Every preset keeps peer delegation to the whole known roster and an independent reviewer path.

## Install

```sh
dsh plugin --profile <profile> add ./farm-roster-android-re
```

Or link it from this checkout and list `dsh-farm-roster-android-re` in `dsh.profile.bundles`.

## Generated files

- `patches/roster.yml`
- `package.json` — manifest, DSH engine range and patch order
- `README.md`, `LICENSE`, `scripts/verify.mjs`, `.github/workflows/ci.yml`

Regenerate from the monorepo with `npm run harness:render`. Check drift with
`npm run harness:check`. A patch replaces a row's whole config, never a partial merge.

## Remove

Remove the package from the profile, or delete it from `profiles/farm-profiles.yaml` and run
the generator. No other plugin needs an edit.
