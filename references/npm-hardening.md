# npm Security Hardening Reference

## Table of Contents

1. [Release Age Gating](#release-age-gating)
2. [Disabling Install Scripts](#disabling-install-scripts)
3. [Blocking Git-Based Dependencies](#blocking-git-based-dependencies)
4. [Allowlisting Install Scripts](#allowlisting-install-scripts)
5. [Full .npmrc Template](#full-npmrc-template)
6. [npx Caveats](#npx-caveats)
7. [npm vs pnpm: Why pnpm is Safer](#npm-vs-pnpm)

---

## Release Age Gating

**Config file:** `.npmrc` (project root or user home `~/.npmrc`)

```ini
# Don't install packages published less than 7 days ago
# Unit: days
publish-time-gate=7
```

**Behavior:**
- When you run `npm install some-package`, npm will install the most recent version
  that was published at least 7 days ago, NOT necessarily the latest version.
- If the latest version was published 3 days ago but a version from 10 days ago exists,
  the 10-day-old version is installed.

**Bypassing for emergencies:**
```bash
# Install the absolute latest version, ignoring the cooldown
npm install some-package@latest --publish-time-gate=0
```

Always explain to the user why you're bypassing the cooldown.

---

## Disabling Install Scripts

**Config file:** `.npmrc`

```ini
# Block all lifecycle scripts (preinstall, install, postinstall, etc.)
ignore-scripts=true
```

**What this blocks:**
- `preinstall` scripts
- `install` scripts
- `postinstall` scripts
- `prepare` scripts (when installing from git)

**What this does NOT block:**
- `npm run build` and other explicitly invoked scripts
- `npm test` and other user-initiated commands

**Why this is critical:** Nearly every supply chain attack uses postinstall scripts to run
malicious code immediately after installation. By disabling them, the attacker's code never
executes even if you install a compromised package.

---

## Blocking Git-Based Dependencies

**Config file:** `.npmrc`

```ini
# Option 1: Block ALL git-based dependencies
allow-git=none

# Option 2: Allow git deps only in root package.json (not in transitive deps)
allow-git=root
```

**Why this matters:** A dependency declared as a Git URL bypasses the npm registry entirely.
The Git repository can contain its own `.npmrc` that re-enables lifecycle scripts, completely
circumventing your `ignore-scripts=true` setting. This was exploited in the TanStack attack.

**Recommended:** Use `allow-git=none` unless you have a specific need for git dependencies.
If you do, use `allow-git=root` so only your explicitly chosen dependencies can use git URLs.

---

## Allowlisting Install Scripts

npm doesn't have a built-in allowlist for install scripts. Use the `@anthropic/lavamoat-allow-scripts`
package to get this behavior:

```bash
npm install --save-dev @anthropic/lavamoat-allow-scripts
```

Then in `package.json`:
```json
{
  "scripts": {
    "preinstall": "npx --yes @anthropic/lavamoat-allow-scripts"
  },
  "@anthropic/lavamoat-allow-scripts": {
    "allowedPackages": {
      "esbuild": true,
      "sharp": true,
      "sqlite3": true
    }
  }
}
```

This provides an explicit allowlist — only packages you've approved can run their install scripts.

---

## Full .npmrc Template

```ini
# ============================================
# SecureMe: npm Supply Chain Security Hardening
# ============================================

# --- Layer 1: Release Age Gating ---
# Don't install packages published less than 7 days ago.
# Most supply chain attacks are caught within hours of publication.
# A 7-day cooldown eliminates the vast majority of threats.
publish-time-gate=7

# --- Layer 2: Disable Install Scripts ---
# Block all lifecycle scripts (preinstall, postinstall, etc.).
# This is the #1 attack vector for supply chain attacks.
# Nearly every compromised package uses postinstall to execute malware.
ignore-scripts=true

# --- Layer 3: Block Git-Based Dependencies ---
# Prevent dependencies from being declared as Git URLs.
# Git repos can ship their own .npmrc that re-enables scripts.
# Use 'none' to block entirely, or 'root' to allow only in root package.json.
allow-git=none

# --- Additional Hardening ---
# Always use exact versions (no ^ or ~ ranges)
save-exact=true

# Require package-lock.json to exist and be up-to-date
package-lock=true
```

---

## npx Caveats

**npx does NOT respect `publish-time-gate`.** It will always install and run the latest version
of a package. This is a known limitation.

**When using npx:**
1. Always verify the package name is correct (no typosquatting)
2. Prefer using `npx` with specific versions: `npx some-package@1.2.3`
3. Warn the user that npx bypasses the cooldown protection
4. Consider whether the task can be done without npx

---

## npm vs pnpm: Why pnpm is Safer

If there is no established package manager in a project, recommend pnpm over npm because:

| Feature | npm | pnpm |
|:--|:--|:--|
| Install scripts disabled by default | ❌ No | ✅ Yes |
| Lock file immune to URL-swap attacks | ❌ No | ✅ Yes |
| Trust policy support | ❌ No | ✅ Yes |
| Exotic subdependency blocking | ❌ No | ✅ Yes |
| CI auto-detects frozen lockfile | ❌ No | ✅ Yes |
| Built-in allowlist for build scripts | ❌ No (needs package) | ✅ Yes (`pnpm approve-builds`) |

npm is the most common package manager, but it has the weakest security defaults. If you must
use npm, apply ALL of the hardening in this document.
