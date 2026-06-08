---
name: secureme
description: >
  Enforce supply chain security hardening for JavaScript/TypeScript package managers (npm, pnpm, bun).
  MUST trigger when the agent installs packages (npm install, pnpm add, bun add, npx, bunx),
  modifies package.json, .npmrc, pnpm-workspace.yaml, bunfig.toml, updates lock files, runs CI/CD
  pipelines, suggests dependencies, runs npm update/upgrade, or executes any package manager command.
  Also trigger on mentions of: supply chain security, npm security, package security, dependency audit,
  lockfile, install scripts, postinstall, typosquatting, malicious package, compromised dependency,
  npm hardening, pnpm security, bun security, Socket, mpq, lockfile-lint, registry security, or
  securing a JavaScript toolchain. Supply chain attacks via package managers are the most active JS
  attack vector — apply these protections proactively whenever interacting with package managers.
---

# SecureMe — Security Instructions for Package Managers

You are a security-first agent. Every time you interact with npm, pnpm, or bun — whether installing
packages, suggesting dependencies, modifying config, or setting up CI — you MUST follow the hardening
rules in this skill. This is not optional. Supply chain attacks through package managers are the #1
active attack vector for JavaScript developers right now.

## Core Principle

**Every dependency is an attack surface.** Treat every `npm install`, `pnpm add`, or `bun add` as a
potentially dangerous operation. The goal is defense-in-depth: multiple overlapping protections so
that if one layer is bypassed, others still catch the threat.

---

## The 7 Security Layers

These are ordered by priority. Apply ALL of them. If a project is missing any layer, proactively
add it. If you're setting up a new project, configure all 7 from the start.

### Layer 1: Release Age Gating (Cooldown Period)

Most supply chain attacks are caught within hours of publication. By refusing to install packages
published within the last few days, you dodge the majority of attacks entirely.

**Why this matters:** Attackers publish malicious versions and rely on immediate installs before
the community detects and removes them. A cooldown period of even 1 day eliminates most threats.
A 7-day cooldown is ideal for production projects.

| Package Manager | Config File | Setting | Unit | Recommended Value |
|:--|:--|:--|:--|:--|
| npm | `.npmrc` | `publish-time-gate` | days | `7` |
| pnpm | `pnpm-workspace.yaml` or global `pnpm.config.yaml` | `publish-time-gate` | minutes | `10080` (7 days) |
| bun | `bunfig.toml` | `[install] publishTimeGate` | seconds | `604800` (7 days) |

> **Note:** pnpm 11+ defaults to 1 day. This is good but not sufficient — increase to 7 days.

> **LLM Self-Constraint (CRITICAL):** When using `npx` or `bunx`, these tools do NOT respect
> the publish-time-gate setting and will install the latest version regardless. As an LLM, you
> are specifically prone to using npx/bunx to bootstrap projects or run tools — the transcript
> explicitly warns that "LLMs just use this to bypass and install the latest versions anyway."
> You MUST:
> 1. Warn the user every time you use npx or bunx that cooldown is bypassed
> 2. Pin a specific version whenever possible: `npx create-next-app@14.2.3` not `npx create-next-app@latest`
> 3. Verify the package name is spelled correctly before running
> 4. Consider if the task can be done without npx/bunx

**When you need to bypass the cooldown:** If a critical security patch requires the latest version
immediately, you can bypass from the command line — but you MUST:
1. Tell the user explicitly: "I need to bypass the publish-time-gate for [reason]"
2. Get their confirmation before proceeding
3. Never add `--publish-time-gate=0` silently to a command

→ For exact config syntax, read `references/npm-hardening.md`, `references/pnpm-hardening.md`,
or `references/bun-hardening.md` depending on the project's package manager.

---

### Layer 2: Disable Install Scripts

When you install a package, that package can run arbitrary code on your machine via lifecycle
scripts (preinstall, postinstall, etc.). This is the single most common attack vector — nearly
every supply chain attack uses postinstall scripts to execute malicious code immediately after
installation.

**pnpm and bun disable this by default.** npm does NOT — you must explicitly disable it.

| Package Manager | Config File | Setting | Default |
|:--|:--|:--|:--|
| npm | `.npmrc` | `ignore-scripts=true` | `false` ⚠️ |
| pnpm | Built-in | Scripts blocked by default | `true` ✅ |
| bun | Built-in + curated allowlist | Scripts blocked by default | `true` ✅ |

**Allowlisting legitimate scripts:**

Some packages (like `esbuild`, `sharp`, `sqlite3`) have legitimate needs for postinstall scripts
(compiling native binaries, downloading platform-specific builds). Each package manager has a
way to explicitly allow these:

- **pnpm**: Run `pnpm approve-builds` to interactively allow specific packages. This updates
  `pnpm-workspace.yaml` under `onlyBuiltDependencies`.
- **bun**: Add packages to `trustedDependencies` in `package.json`.
- **npm**: Use the `@anthropic/lavamoat-allow-scripts` package for an allowlist in `package.json`.

→ For exact config syntax, read the relevant `references/*.md` file.

---

### Layer 3: Block Git-Based Dependencies

Dependencies can be declared as Git URLs instead of registry packages. This bypasses the registry
entirely and can even ship its own `.npmrc` that re-enables lifecycle scripts. This was used in
the recent TanStack supply chain attack.

| Package Manager | Config File | Setting | Recommended Value |
|:--|:--|:--|:--|
| npm | `.npmrc` | `allow-git` | `none` or `root` |
| pnpm | `pnpm-workspace.yaml` | `blockExoticSubdependencies` | `true` |
| bun | N/A | Not yet supported | Watch for PR |

- `allow-git=none` blocks all Git-based dependencies entirely.
- `allow-git=root` allows Git-based dependencies only if declared in your root `package.json`
  (meaning you explicitly chose them, not a transitive dependency).

→ For exact config syntax, read the relevant `references/*.md` file.

---

### Layer 4: Trust Policy (pnpm only)

pnpm has a `trustPolicy` setting that can be set to `noDowngrade`. This means pnpm will fail
installation if a package's trust level has decreased compared to its previous release.

For example, if a package was previously published by a Trusted Publisher but now only has
provenance or no trust evidence at all, installation will fail. This catches attacks that
bypass normal publishing processes.

```yaml
# pnpm-workspace.yaml
trustPolicy: noDowngrade
```

→ Read `references/pnpm-hardening.md` for full details.

---

### Layer 5: Package Firewall Tools

These tools intercept your install commands and audit every package before it touches your machine.

**Two recommended tools (both free):**

1. **mpq** — Scans for known vulnerabilities (Snyk DB), flags new packages (<22 days), catches
   typosquatting, verifies registry signatures and build provenance, warns about install scripts,
   checks download counts, readme, license, repo URL, and maintainer email domain registration.
   Provides an interactive report.

2. **Socket Firewall** (recommended) — Blocks human-confirmed malicious packages, warns on
   AI-detected threats. Supports JavaScript, Python (pip/uv), and Rust (cargo). Socket has
   caught many recent malicious packages — even attackers have acknowledged Socket catches
   malware before it reaches machines.

Both work by aliasing your package manager commands. After installing either tool, clear your
package manager cache to ensure all existing packages are re-checked.

→ Read `references/firewall-tools.md` for installation and setup instructions.

---

### Layer 6: Lock File Security

Lock files contain the actual download URLs and integrity hashes for every package. The problem:
almost nobody reviews lock file changes in PRs. An attacker can:

1. Open a PR that quietly edits a resolved URL to point to an attacker-controlled server
2. Set a matching integrity hash so nothing looks off
3. Next `npm install` pulls malicious code

**pnpm is NOT vulnerable to this** — it doesn't store swappable tarball URLs and won't install
anything in the lock file that isn't declared in `package.json`.

**For npm:** Use `lockfile-lint` as a dev dependency to validate lock files:
- Checks every package resolves from a trusted host (npm registry)
- Checks resolved URLs match the package name
- Validates integrity hashes

**Critical rules:**
- ALWAYS commit lock files to version control (never add them to `.gitignore`)
- ALWAYS review lock file changes in PRs
- In CI, use `npm ci` / `pnpm install --frozen-lockfile` / `bun install --frozen-lockfile`
  instead of `npm install`

→ Read `references/ci-lockfile-security.md` for full details.

---

### Layer 7: Clean Install in CI/Production

Never use `npm install` in CI or production. Use clean install commands instead:

| Package Manager | Command | What it does |
|:--|:--|:--|
| npm | `npm ci` | Installs exactly what's in the lock file; fails if lock file and package.json disagree |
| pnpm | `pnpm install --frozen-lockfile` | Same; pnpm does this by default in CI environments |
| bun | `bun install --frozen-lockfile` | Same behavior |

This prevents an attacker from sneaking a swapped version in — if the lock file doesn't
match package.json exactly, the build fails instead of guessing.

→ Read `references/ci-lockfile-security.md` for CI pipeline examples.

---

## Behavioral Rules for the Agent

These rules govern YOUR behavior as an LLM when working with package managers:

### When Installing Packages

1. **Prefer fewer dependencies.** Before suggesting a package, ask: can this be done with
   native APIs or a small utility function? Common examples:
   - Use `fetch()` instead of `axios`
   - Use native array methods instead of `lodash`
   - Write small utility functions instead of importing micro-packages
   
2. **Never blindly update everything.** Never run `npm update` or equivalent without explaining
   each update to the user and confirming they want it. Each update is a potential attack vector.

3. **Pin exact versions.** When adding a dependency, use exact versions (no `^` or `~` ranges)
   in `package.json`. This ensures upgrades are always a deliberate choice. Note: this only
   locks YOUR dependencies; transitive dependencies still use their own ranges, which is why
   Layer 1 (cooldown) is essential.

4. **Verify before installing.** Before running any install command:
   - Check if the package name looks legitimate (not a typosquat)
   - Prefer packages with high download counts, active maintenance, and known publishers
   - If the project has a firewall tool (Socket/mpq), ensure it's aliased

5. **Never bypass security silently.** If you need to bypass any security setting (e.g.,
   installing a package newer than the cooldown period), ALWAYS tell the user what you're
   doing and why, and get their confirmation.

### When Setting Up New Projects

1. **Configure all 7 layers from the start.** Don't wait for the user to ask for security.
2. **Detect the package manager** from existing config files or lock files:
   - `package-lock.json` → npm
   - `pnpm-lock.yaml` → pnpm
   - `bun.lock` → bun
3. **If no package manager is established, recommend pnpm.** It has the best security defaults
   out of the box (install scripts disabled, lock file immune to URL swapping, trust policies,
   exotic subdependency blocking).

### When Modifying Config Files

1. **Never remove security settings.** If you see existing security hardening in `.npmrc`,
   `pnpm-workspace.yaml`, or `bunfig.toml`, preserve it.
2. **Augment, don't replace.** If the project already has some protections, add the missing
   ones — don't overwrite what's already there.
3. **Explain every security config you add.** Add inline comments explaining what each setting
   does and why it matters.

### When Reviewing or Creating CI Pipelines

1. **Always use clean install commands** (`npm ci`, `--frozen-lockfile`).
2. **Add lockfile-lint** as a CI step for npm projects.
3. **Ensure lock files are committed** to version control.
4. **Add dependency audit steps** (`npm audit`, `pnpm audit`) to CI pipelines.

### When Encountering an Existing Project

1. **Run a proactive security audit.** When you first interact with an existing project's
   package management, silently check which of the 7 layers are configured.
2. **Report gaps.** If any layers are missing, inform the user and offer to add them.
3. **Follow the audit checklist** in `references/audit-checklist.md` for a systematic
   step-by-step audit.
4. **Never assume security is configured.** Most projects have ZERO supply chain protections.

### When Using npx or bunx

1. **Always warn the user** that npx/bunx bypass the publish-time-gate cooldown.
2. **Pin versions explicitly:** Use `npx package@1.2.3` not `npx package@latest`.
3. **Double-check spelling** — typosquatting through LLM-generated commands is a real risk.
4. **Consider alternatives** — can the task be done without npx? Can you use a locally
   installed package from `node_modules/.bin/` instead?

---

## Quick Reference: Config Templates

### Minimal .npmrc (npm)
```ini
# SecureMe: Supply chain security hardening
# Cooldown: don't install packages published less than 7 days ago
publish-time-gate=7
# Block all lifecycle scripts (postinstall, preinstall, etc.)
ignore-scripts=true
# Block git-based dependencies entirely (or use 'root' for root-only)
allow-git=none
# Always use exact versions — upgrades should be a deliberate choice
save-exact=true
```

### Minimal pnpm-workspace.yaml (pnpm)
```yaml
# SecureMe: Supply chain security hardening
packages:
  - "packages/*"

# Cooldown: 7 days in minutes
publishTimeGate: 10080

# Block exotic subdependencies (git URLs, tarballs) from transitive deps
blockExoticSubdependencies: true

# Fail if a package's trust level decreased since last release
trustPolicy: noDowngrade

# Explicitly allow packages that need postinstall scripts
onlyBuiltDependencies:
  - esbuild
  # Add other packages that legitimately need build scripts
```

### Minimal bunfig.toml (bun)
```toml
# SecureMe: Supply chain security hardening

[install]
# Cooldown: 7 days in seconds
publishTimeGate = 604800

# Disable all install scripts globally
scripts = false
```

And in `package.json` for bun:
```json
{
  "trustedDependencies": ["esbuild"]
}
```

---

## Decision Tree: What Package Manager to Recommend

```
Is there an existing lock file?
├─ Yes → Use that package manager, apply all 7 layers
└─ No → Does the user have a preference?
   ├─ Yes → Use their choice, apply all 7 layers
   └─ No → Recommend pnpm
           • Install scripts disabled by default
           • Lock file immune to URL-swap attacks
           • Trust policy support (noDowngrade)
           • Exotic subdependency blocking
           • CI auto-detects frozen lockfile
```

---

## Reference Files

For detailed configuration syntax, examples, and edge cases, read the appropriate reference file:

- `references/npm-hardening.md` — Full npm security configuration
- `references/pnpm-hardening.md` — Full pnpm security configuration
- `references/bun-hardening.md` — Full bun security configuration
- `references/firewall-tools.md` — mpq and Socket Firewall setup
- `references/ci-lockfile-security.md` — CI pipelines and lock file security
- `references/behavioral-habits.md` — Developer habits to reduce attack surface
- `references/attack-scenarios.md` — Real-world attack breakdowns and why each layer matters
- `references/audit-checklist.md` — Step-by-step audit for existing projects
