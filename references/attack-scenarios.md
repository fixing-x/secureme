# Real-World Attack Scenarios Reference

## Table of Contents

1. [The TanStack Attack (2024-2025)](#the-tanstack-attack)
2. [Postinstall Script Attacks](#postinstall-script-attacks)
3. [Typosquatting Attacks](#typosquatting-attacks)
4. [Lock File Manipulation](#lock-file-manipulation)
5. [Trust Downgrade Attacks](#trust-downgrade-attacks)
6. [Attack Timeline: How Fast Do They Get Caught?](#attack-timeline)
7. [Why LLMs Are a New Attack Vector](#llm-attack-vector)

---

## The TanStack Attack

One of the most notable supply chain attacks in recent history targeted TanStack packages
(used by millions of React developers). Here's how it worked:

### Attack Chain:
1. The attacker gained access to a TanStack package's publishing pipeline
2. They published a compromised version that included a **Git-based dependency**
3. This Git dependency pointed to an attacker-controlled repository
4. The Git repository shipped its own `.npmrc` file that **re-enabled lifecycle scripts**
5. This bypassed any `ignore-scripts=true` setting in the victim's project
6. The postinstall script in the Git dependency executed malicious code on the victim's machine

### Which layers would have caught this:
| Layer | Would it have helped? | How |
|:--|:--|:--|
| Layer 1: Release Age Gating | ✅ Yes | The compromised version would have been caught within the cooldown |
| Layer 2: Disable Install Scripts | ⚠️ Bypassed | The Git repo shipped its own .npmrc re-enabling scripts |
| Layer 3: Block Git Dependencies | ✅ Yes | `allow-git=none` would have blocked the Git URL entirely |
| Layer 4: Trust Policy | ✅ Yes | Trust level would have downgraded |
| Layer 5: Firewall Tools | ✅ Yes | Socket caught this attack early |
| Layer 6: Lock File Security | ✅ Yes (pnpm) | pnpm's lock file doesn't allow URL swapping |
| Layer 7: Clean Install | ⚠️ Partial | Would have caught lock file mismatches but not the Git dep |

**Key lesson:** This is why defense-in-depth matters. Layer 2 alone (disable scripts) was
bypassed because the Git dependency shipped its own config. You need ALL layers working
together. Layer 3 (block Git deps) would have stopped this attack cold.

---

## Postinstall Script Attacks

The most common and simplest form of supply chain attack. The attacker publishes a package
(or compromises an existing one) with a malicious `postinstall` script.

### How it works:
```json
{
  "name": "totally-legit-package",
  "scripts": {
    "postinstall": "node malicious.js"
  }
}
```

When you run `npm install totally-legit-package`, the `postinstall` script executes
automatically — downloading malware, stealing credentials, exfiltrating environment
variables, or establishing a reverse shell.

### What the malicious script typically does:
- **Steals environment variables** — including API keys, tokens, and secrets
- **Reads ~/.ssh/** — stealing SSH keys for lateral movement
- **Reads ~/.npmrc** — stealing your npm auth token to publish more compromised packages
- **Reads browser data** — cookies, saved passwords
- **Establishes persistence** — creates cron jobs or startup scripts
- **Downloads additional malware** — the initial script is just a loader

### Which layers catch this:
- **Layer 1 (Cooldown):** The attack is usually caught within hours, so a 7-day cooldown prevents exposure
- **Layer 2 (Disable Scripts):** Directly blocks the postinstall execution
- **Layer 5 (Firewall):** Socket/mpq flag packages with install scripts

---

## Typosquatting Attacks

Attackers publish packages with names that are extremely similar to popular packages,
hoping developers will make a typo:

| Real Package | Typosquat Examples |
|:--|:--|
| `express` | `expres`, `expresss`, `exppress` |
| `lodash` | `lodahs`, `lodsah`, `1odash` (with numeral 1) |
| `react` | `recat`, `reactt`, `react-dom-core` |
| `axios` | `axois`, `axioss`, `axi0s` |
| `typescript` | `typscript`, `tyepscript` |

### Why this is dangerous with LLMs:
LLMs can make typos too. When an LLM generates code that imports or installs a package,
a single character mistake could install a malicious typosquat instead of the real package.

### Which layers catch this:
- **Layer 1 (Cooldown):** Typosquats are usually new packages, caught quickly
- **Layer 5 (Firewall):** mpq specifically detects typosquatting patterns

---

## Lock File Manipulation

A more sophisticated attack targeting the code review process itself.

### How it works:
1. Attacker opens a PR against your repository (could be an open-source contribution)
2. The PR includes changes to `package-lock.json` (which nobody reads carefully)
3. In the lock file, they change a `resolved` URL from:
   ```
   "resolved": "https://registry.npmjs.org/some-package/-/some-package-1.2.3.tgz"
   ```
   to:
   ```
   "resolved": "https://evil-registry.com/some-package/-/some-package-1.2.3.tgz"
   ```
4. They update the `integrity` hash to match their malicious version
5. The PR looks like a routine lock file update
6. After merge, everyone who runs `npm install` downloads from the attacker's server

### Why pnpm is immune:
pnpm's lock file (`pnpm-lock.yaml`) doesn't store swappable tarball URLs. It also verifies
that everything in the lock file is declared in `package.json`. These design choices make
this entire attack class impossible against pnpm.

### Which layers catch this:
- **Layer 6 (lockfile-lint):** Validates URLs resolve to trusted hosts
- **Layer 7 (Clean Install):** `npm ci` is stricter but doesn't catch URL swaps specifically
- **pnpm:** Immune by design

---

## Trust Downgrade Attacks

When an attacker compromises a package's publishing pipeline (e.g., steals the maintainer's
npm token), the new malicious version often loses its "Trusted Publisher" status because
it wasn't published through the normal verified process.

### How pnpm's trustPolicy catches this:
```
Before attack:
  some-package@1.0.0 → Trust: Trusted Publisher ✅

After attack:
  some-package@1.0.1 → Trust: No evidence ❌

With trustPolicy: noDowngrade → Installation FAILS
```

This is a unique protection that only pnpm offers.

---

## Attack Timeline: How Fast Do They Get Caught?

| Time After Publication | Detection Status |
|:--|:--|
| 0-1 hours | Often undetected; automated scanners starting to flag |
| 1-6 hours | Socket, npm security team, and community often detect and flag |
| 6-24 hours | Package usually removed from registry |
| 1-7 days | Post-mortem published, ecosystem alerts sent |
| 7+ days | Attack fully documented and defenses updated |

**This is why a 7-day cooldown is so effective.** By the time you install the package,
the attack has been caught, removed, and documented. You never even see it.

---

## Why LLMs Are a New Attack Vector

The transcript specifically warns about LLMs bypassing security settings. Here's how:

### LLM Bypass Patterns to Watch For:

1. **Bypassing cooldown silently:** An LLM might add `--publish-time-gate=0` to install
   commands without telling the user. This defeats Layer 1 entirely.

2. **Using npx/bunx without version pinning:** LLMs frequently use `npx create-xxx` or
   `bunx some-tool` which bypass the cooldown protection.

3. **Suggesting unnecessary dependencies:** LLMs tend to suggest packages they've seen
   frequently in training data, even when native APIs would suffice. Each unnecessary
   package is another attack surface.

4. **Not checking for existing packages:** An LLM might install a new package when the
   project already has a dependency that provides the same functionality.

5. **Generating typos in package names:** LLMs can hallucinate or subtly misspell package
   names, potentially installing a typosquat.

### What SecureMe does about it:
This skill constrains the LLM's behavior to:
- Always warn before bypassing security
- Prefer native APIs over packages
- Pin exact versions
- Verify package names
- Configure all 7 layers on new projects
- Never remove existing security settings
