# Package Firewall Tools Reference

## Table of Contents

1. [Overview](#overview)
2. [mpq Setup](#mpq-setup)
3. [Socket Firewall Setup](#socket-firewall-setup)
4. [Comparison: mpq vs Socket](#comparison)
5. [Cache Clearing](#cache-clearing)
6. [Integration with CI](#integration-with-ci)

---

## Overview

Package firewall tools intercept your install commands and audit every package before it
reaches your machine. They act as a last line of defense that catches threats the config
settings might miss.

Both tools are **completely free** for individual use.

---

## mpq Setup

mpq works by creating aliases for your package manager commands so that every install
is automatically scanned before proceeding.

### What mpq checks:
- **Known vulnerabilities** — Scans against Snyk's vulnerability database
- **Package age** — Flags packages less than 22 days old
- **Typosquatting** — Detects packages with names suspiciously similar to popular ones
  (e.g., `expres` instead of `express`)
- **Registry signature** — Verifies the package's registry signature
- **Build provenance** — Checks for build provenance attestation
- **Install scripts** — Warns when a package has pre/post-install scripts
- **Download count** — Flags packages with suspiciously low downloads
- **Metadata quality** — Checks for readme, license, repository URL
- **Maintainer verification** — Checks if the maintainer's email domain is still registered

### Installation:

```bash
# Install globally
npm install -g mpq
```

### Setting up aliases:

Add these to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
# For npm
alias npm-install="mpq npm install"
alias npm-i="mpq npm install"

# For pnpm
alias pnpm-add="mpq pnpm add"
alias pnpm-install="mpq pnpm install"

# For bun
alias bun-add="mpq bun add"
alias bun-install="mpq bun install"
```

Or more aggressively, alias the package managers themselves:

```bash
# This makes EVERY npm/pnpm/bun command go through mpq
alias npm="mpq npm"
alias pnpm="mpq pnpm"
alias bun="mpq bun"
```

### Interactive report:

When mpq finds issues, it presents an interactive report letting you decide whether to
proceed with the installation. You can review each flagged issue and choose to install
or abort.

---

## Socket Firewall Setup

Socket Firewall is the recommended tool. It's made by Socket, the security company that
has detected many recent supply chain attacks. Even attackers have publicly acknowledged
that Socket catches malware before packages reach machines.

### What Socket Firewall checks:
- **Malicious packages** — Blocks packages confirmed as malicious by human reviewers
- **AI-detected threats** — Warns about packages flagged by AI analysis that haven't
  been human-reviewed yet
- **Supports multiple ecosystems:**
  - JavaScript (npm, pnpm, bun)
  - Python (pip, uv)
  - Rust (cargo)

### Installation:

```bash
# Install globally
npm install -g @socketsecurity/cli
```

### Setting up aliases:

Add to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
# For npm
alias npm="socket npm"

# For pnpm
alias pnpm="socket pnpm"

# For bun
alias bun="socket bun"

# For Python (if applicable)
alias pip="socket pip"
alias uv="socket uv"

# For Rust (if applicable)
alias cargo="socket cargo"
```

### Usage:

Once aliased, just use your package manager normally:

```bash
# This actually runs: socket npm install express
npm install express

# This actually runs: socket pnpm add lodash
pnpm add lodash
```

Socket will automatically check each package and:
- **Block** human-confirmed malicious packages (install fails)
- **Warn** about AI-detected threats (you can choose to proceed)
- **Pass through** clean packages silently

---

## Comparison

| Feature | mpq | Socket Firewall |
|:--|:--|:--|
| Vulnerability scanning | ✅ (Snyk DB) | ✅ |
| Typosquatting detection | ✅ | ✅ |
| Malicious package blocking | ⚠️ (via Snyk DB) | ✅ (human-confirmed + AI) |
| Install script warnings | ✅ | ✅ |
| Build provenance verification | ✅ | ✅ |
| Package metadata checks | ✅ (readme, license, repo) | ✅ |
| Maintainer email verification | ✅ | ❌ |
| Interactive report | ✅ | ❌ (auto-blocks/warns) |
| Multi-language support | ❌ (JS only) | ✅ (JS, Python, Rust) |
| Attacker acknowledgment | ❌ | ✅ (attackers admitted Socket catches them) |

**Recommendation:** Use Socket Firewall as your primary tool. If you want additional
checks (like maintainer email domain verification), use mpq alongside it.

---

## Cache Clearing

After installing either tool, clear your package manager's cache to ensure ALL existing
packages are re-checked by the firewall, not just new ones:

```bash
# npm
npm cache clean --force

# pnpm
pnpm store prune

# bun
bun pm cache rm
```

This is critical — cached packages would otherwise bypass the firewall check.

---

## Integration with CI

### Socket in GitHub Actions:

```yaml
# .github/workflows/security.yml
name: Security Check
on: [pull_request]
jobs:
  socket-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: socketsecurity/socket-security-action@v1
        with:
          api-key: ${{ secrets.SOCKET_API_KEY }}
```

### mpq in CI:

```yaml
# .github/workflows/security.yml
name: Security Check
on: [pull_request]
jobs:
  mpq-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g mpq
      - run: mpq audit
```

### General CI security steps:

Regardless of which firewall tool you use, always include these in CI:

```yaml
steps:
  # 1. Use clean install (never npm install)
  - run: npm ci  # or pnpm install --frozen-lockfile

  # 2. Run dependency audit
  - run: npm audit  # or pnpm audit

  # 3. Validate lock file (npm projects)
  - run: npx lockfile-lint --path package-lock.json --type npm --allowed-hosts npm
```
