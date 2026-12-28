# VI-Patch for PS5 firmware 14.23

This fork distributes a firmware 14.23 build of [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch). Keep the upstream credits and distinguish PS5 firmware from GTA VI game versions in the README and release notes.

## Packaging

- Keep the firmware label in the release title and both Payload Manager names. Use the tag format `v<upstream-version>-fw14.23`.
- The tracked `src/vi-patch.elf` and the release asset `vi-patch.elf` must match byte for byte. Check the target firmware before accepting an upstream binary update.
- Keep `vi-patch-fw1423` as the catalog ID so the fork can coexist with upstream sources. The release workflow expects the filename `vi-patch.elf`.
- Keep personal settings, logs and device details out of commits and releases.

## Verification

Run `python3 -B src/check_caves.py` for source changes. For a release, run the catalog generator as specified in `.github/workflows/payload-manager.yml`. Check the generated tag, repository URLs, icon key and SHA-256 against the release files.

After publication, fetch `payloads.json` and `icons.json` through the latest release URLs. Verify that the catalog download matches the tagged binary. Record any hardware tests separately from these packaging checks.
