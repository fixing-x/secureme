# Bun Security Hardening Reference

## Table of Contents

1. [Release Age Gating](#release-age-gating)
2. [Install Scripts](#install-scripts)
3. [Trusted Dependencies](#trusted-dependencies)
4. [Inspecting Untrusted Packages](#inspecting-untrusted-packages)
5. [Git-Based Dependencies](#git-based-dependencies)
6. [Full bunfig.toml Template](#full-bunfig-template)
7. [bunx Caveats](#bunx-caveats)
8. [Lock File Considerations](#lock-file-considerations)

---

## Release Age Gating

**Config file:** `bunfig.toml` (project root or global `~/.bunfig.toml`)

```toml
[install]
# Don't install packages published less than 7 days ago
# Unit: SECONDS (not days or minutes!)
publishTimeGate = 604800  # 7 days = 7 * 24 * 60 * 60 = 604800 seconds
```

**Important:** The unit is SECONDS. This is different from npm (days) and pnpm (minutes).

| Duration | Seconds |
|:--|:--|
| 1 day | 86400 |
| 3 days | 259200 |
| 7 days (recommended) | 604800 |
| 14 days | 1209600 |

---

## Install Scripts

Bun blocks lifecycle scripts by default, similar to pnpm. However, bun maintains a
**curated allowlist** of popular packages that are allowed to run install scripts out
of the box. This includes packages like:

- `esbuild`
- `@parcel/watcher`
- Other commonly used packages with legitimate native compilation needs

**To completely disable all scripts (including the curated list):**

```toml
[install]
# Disable ALL install scripts, including the curated allowlist
scripts = false
```

---

## Trusted Dependencies

To explicitly control which packages can run install scripts, use `trustedDependencies`
in your `package.json`:

```json
{
  "trustedDependencies": ["esbuild", "sharp"]
}
```

**Important behavior:**
- When `trustedDependencies` is set, it should override bun's default curated list.
- **Known bug:** Setting `trustedDependencies` to an empty array `[]` should theoretically
  block all scripts, but this doesn't always work as expected. As a workaround, put a
  single known-safe package in the array if you want to effectively disable the default list:
  ```json
  {
    "trustedDependencies": ["esbuild"]
  }
  ```

---

## Inspecting Untrusted Packages

Bun provides commands to inspect which packages want to run scripts:

```bash
# See which packages want to run scripts but aren't trusted yet
bun pm untrusted

# Trust a specific package (allow it to run scripts)
bun pm trust some-package
```

These commands help you audit and explicitly approve packages that need build scripts.

---

## Git-Based Dependencies

**Bun does NOT currently have a setting to block Git-based dependencies.**

There is an open PR to add this feature. Until it lands:

1. Be extra vigilant when reviewing `package.json` for git-based dependencies
2. Manually audit any dependency that uses a Git URL:
   ```json
   {
     "dependencies": {
       "suspicious-pkg": "git+https://github.com/user/repo.git"
     }
   }
   ```
3. Prefer registry-based packages exclusively
4. If possible, use pnpm's `blockExoticSubdependencies` instead for projects where
   git dependency blocking is critical

---

## Full bunfig.toml Template

```toml
# ============================================
# SecureMe: Bun Supply Chain Security Hardening
# ============================================

[install]
# --- Layer 1: Release Age Gating ---
# Don't install packages published less than 7 days ago (in seconds).
# Most supply chain attacks are caught within hours of publication.
# 7 days = 604800 seconds
publishTimeGate = 604800

# --- Layer 2: Disable Install Scripts ---
# Completely disable all install scripts, including bun's curated allowlist.
# Individual packages can be allowed via trustedDependencies in package.json.
scripts = false
```

And in `package.json`:

```json
{
  "trustedDependencies": [
    "esbuild"
  ]
}
```

---

## bunx Caveats

**bunx does NOT respect `publishTimeGate`.** It will always install and run the latest version
of a package, just like npx.

**When using bunx:**
1. Always verify the package name is correct (watch for typosquatting)
2. Prefer using `bunx` with specific versions: `bunx some-package@1.2.3`
3. Warn the user that bunx bypasses the cooldown protection
4. Consider whether the task can be done without bunx

There is an open PR in bun to fix this behavior.

---

## Lock File Considerations

Bun uses `bun.lock` as its lock file. There is limited public documentation on whether
bun's lock file is vulnerable to the same URL-swap attack that affects npm's
`package-lock.json`.

**Recommended precautions until clarity:**
1. Always commit `bun.lock` to version control
2. Review lock file changes in PRs
3. Use `bun install --frozen-lockfile` in CI
4. Consider adding `lockfile-lint` or similar validation if the project is high-security
