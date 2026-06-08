# pnpm Security Hardening Reference

## Table of Contents

1. [Release Age Gating](#release-age-gating)
2. [Install Scripts (Default Behavior)](#install-scripts)
3. [Approving Build Scripts](#approving-build-scripts)
4. [Blocking Exotic Subdependencies](#blocking-exotic-subdependencies)
5. [Trust Policy](#trust-policy)
6. [Lock File Security](#lock-file-security)
7. [Full pnpm-workspace.yaml Template](#full-pnpm-workspace-template)
8. [Global Config](#global-config)

---

## Release Age Gating

pnpm supports publish-time-gate in two locations:

### Per-Project (pnpm-workspace.yaml)

```yaml
# Don't install packages published less than 7 days ago
# Unit: MINUTES (not days or seconds!)
publishTimeGate: 10080  # 7 days = 7 * 24 * 60 = 10080 minutes
```

### Global (~/.config/pnpm/rc or pnpm.config.yaml)

```yaml
publishTimeGate: 10080
```

**Important notes:**
- pnpm 11+ defaults to 1 day (1440 minutes). This is good baseline protection, but increase
  to 7 days for production projects.
- The unit is MINUTES (unlike npm which uses days, and bun which uses seconds).

**Bypassing for emergencies:**
```bash
# Install the latest version, ignoring the cooldown
pnpm add some-package --publish-time-gate=0
```

---

## Install Scripts

pnpm blocks lifecycle scripts (postinstall, preinstall, etc.) by default since version 10.
No configuration needed — this is on by default.

When you install a package that has postinstall scripts, pnpm will tell you about it but
won't run them. For example:

```
 WARN  esbuild has a postinstall script that was not executed.
```

---

## Approving Build Scripts

When a package has a legitimate need for postinstall scripts (like esbuild, sharp, or sqlite3),
you can explicitly approve it:

### Interactive approval

```bash
pnpm approve-builds
```

This shows you which packages want to run scripts and lets you choose which ones to allow.

### Manual configuration in pnpm-workspace.yaml

```yaml
onlyBuiltDependencies:
  - esbuild
  - sharp
  - sqlite3
  - "@parcel/watcher"
```

### Per-install allowance

```bash
pnpm add some-package --allow-build=some-package
```

### Checking which packages need build scripts

```bash
pnpm approve-builds --list
```

---

## Blocking Exotic Subdependencies

This prevents transitive dependencies from using Git repos, tarball URLs, or other non-registry
sources. Only YOUR direct dependencies (those in your root package.json) can use exotic sources.

```yaml
# pnpm-workspace.yaml
blockExoticSubdependencies: true
```

**Why this matters:** The TanStack attack used Git-based dependencies in transitive packages
to bypass registry security checks. With this setting, only packages YOU explicitly declared
can use non-registry sources.

---

## Trust Policy

pnpm has a unique `trustPolicy` setting that monitors the trust level of packages over time:

```yaml
# pnpm-workspace.yaml
trustPolicy: noDowngrade
```

**What this does:** pnpm will fail installation if a package's trust level has decreased
compared to its previous release. Trust levels from highest to lowest:

1. **Trusted Publisher** — Published by a verified publisher
2. **Provenance** — Has build provenance attestation
3. **No evidence** — No trust signals

So if a package was previously published by a Trusted Publisher (level 1) but a new version
only has provenance (level 2) or no evidence (level 3), installation fails.

**Why this catches attacks:** Most supply chain attacks involve compromising a package's
publishing pipeline. When this happens, the package often loses its Trusted Publisher status.
This setting catches that downgrade automatically.

---

## Lock File Security

pnpm's lock file (`pnpm-lock.yaml`) is inherently more secure than npm's:

- **No swappable tarball URLs** — Unlike npm's `package-lock.json`, pnpm doesn't store
  tarball URLs that can be quietly swapped to point to an attacker's server.
- **Declaration verification** — pnpm won't install anything in the lock file that isn't
  also declared in `package.json`.

These properties mean pnpm is NOT vulnerable to the lock file manipulation attack that
affects npm.

### Frozen lockfile in CI

```bash
# Explicit flag
pnpm install --frozen-lockfile

# Or use the CI command alias
pnpm ci
```

pnpm automatically uses `--frozen-lockfile` when it detects a CI environment (when the `CI`
environment variable is set). No extra configuration needed.

---

## Full pnpm-workspace.yaml Template

```yaml
# ============================================
# SecureMe: pnpm Supply Chain Security Hardening
# ============================================

# Define your workspace packages
packages:
  - "packages/*"
  - "apps/*"

# --- Layer 1: Release Age Gating ---
# Don't install packages published less than 7 days ago (in minutes).
# Most supply chain attacks are caught within hours of publication.
publishTimeGate: 10080

# --- Layer 3: Block Exotic Subdependencies ---
# Only YOUR direct dependencies can use Git repos, tarball URLs, etc.
# Transitive dependencies are restricted to the npm registry.
blockExoticSubdependencies: true

# --- Layer 4: Trust Policy ---
# Fail if a package's trust level decreased since last release.
# Catches attacks that bypass normal publishing processes.
trustPolicy: noDowngrade

# --- Layer 2: Allowlisted Build Scripts ---
# Only these packages are allowed to run postinstall scripts.
# All others are blocked by default (pnpm 10+).
onlyBuiltDependencies:
  - esbuild
  # Add packages that legitimately need build scripts:
  # - sharp
  # - sqlite3
  # - "@parcel/watcher"
```

---

## Global Config

For system-wide defaults, create or edit `~/.config/pnpm/rc`:

```ini
# Apply 7-day cooldown globally
publish-time-gate=10080
```

Or use `pnpm.config.yaml` in your home directory for the same effect.

Project-level settings in `pnpm-workspace.yaml` override global settings.
