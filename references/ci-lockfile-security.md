# CI & Lock File Security Reference

## Table of Contents

1. [The Lock File Attack](#the-lock-file-attack)
2. [Package Manager Vulnerability Matrix](#vulnerability-matrix)
3. [lockfile-lint Setup](#lockfile-lint-setup)
4. [Clean Install Commands](#clean-install-commands)
5. [CI Pipeline Templates](#ci-pipeline-templates)
6. [Lock File Best Practices](#lock-file-best-practices)

---

## The Lock File Attack

Lock files (`package-lock.json`, `pnpm-lock.yaml`, `bun.lock`) store the exact download
URL and integrity hash for every package in your project. The attack works like this:

1. An attacker opens a PR against your repository
2. They quietly edit a `resolved` URL in the lock file to point to a package on their server
3. They update the matching `integrity` hash so nothing looks suspicious
4. The PR looks innocent — maybe it's a "dependency update" or "lockfile refresh"
5. Nobody reviews lock file changes because they're huge and opaque
6. Once merged, the next `npm install` pulls code from the attacker's server

**This is a real attack vector that has been used in the wild.**

---

## Vulnerability Matrix

| Package Manager | Lock File | Vulnerable to URL Swap? | Why |
|:--|:--|:--|:--|
| npm | `package-lock.json` | ✅ **YES** | Stores tarball URLs that can be swapped |
| pnpm | `pnpm-lock.yaml` | ❌ **NO** | No swappable tarball URLs; won't install packages not in package.json |
| bun | `bun.lock` | ⚠️ **Unknown** | Limited documentation; treat as potentially vulnerable |

**If you use npm,** you MUST use `lockfile-lint` to protect against this attack.
**If you use pnpm,** you're already protected by design.
**If you use bun,** apply defensive measures until the security model is clarified.

---

## lockfile-lint Setup

lockfile-lint validates your lock file to ensure no URLs have been tampered with.

### Installation:

```bash
npm install --save-dev lockfile-lint
```

### Configuration (`.lockfile-lintrc.json`):

```json
{
  "path": "package-lock.json",
  "type": "npm",
  "allowedHosts": ["npm"],
  "validateHttps": true,
  "validateIntegrity": true,
  "validatePackageNames": true
}
```

### What it checks:
- **Allowed hosts:** Every package resolves from a trusted host (npm registry)
- **HTTPS:** All URLs use HTTPS
- **Integrity:** Integrity hashes are present and valid
- **Package names:** Resolved URLs match the declared package name

### Running it:

```bash
# Using the config file
npx lockfile-lint

# Or with command-line arguments
npx lockfile-lint \
  --path package-lock.json \
  --type npm \
  --allowed-hosts npm \
  --validate-https \
  --validate-integrity \
  --validate-package-names
```

### Adding to package.json scripts:

```json
{
  "scripts": {
    "lint:lockfile": "lockfile-lint --path package-lock.json --type npm --allowed-hosts npm --validate-https --validate-integrity"
  }
}
```

---

## Clean Install Commands

**Never use `npm install` in CI or production.** Always use clean install commands:

| Package Manager | Clean Install Command | Alternative |
|:--|:--|:--|
| npm | `npm ci` | — |
| pnpm | `pnpm install --frozen-lockfile` | `pnpm ci` |
| bun | `bun install --frozen-lockfile` | `bun ci` |

### What clean install does differently from regular install:

| Behavior | `npm install` | `npm ci` |
|:--|:--|:--|
| Reads lock file | ✅ | ✅ |
| Updates lock file | ✅ (if deps changed) | ❌ (fails instead) |
| Respects lock file exactly | ⚠️ (may add/update) | ✅ |
| Fails on mismatch | ❌ (auto-resolves) | ✅ |
| Deletes node_modules first | ❌ | ✅ |

### pnpm CI auto-detection:

pnpm automatically uses `--frozen-lockfile` when it detects a CI environment (when the
`CI` environment variable is set). No extra configuration needed.

---

## CI Pipeline Templates

### GitHub Actions (npm)

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      # Validate lock file integrity
      - name: Lint lock file
        run: npx lockfile-lint --path package-lock.json --type npm --allowed-hosts npm --validate-https --validate-integrity

      # Clean install — fails if lock file doesn't match package.json
      - name: Install dependencies
        run: npm ci

      # Audit for known vulnerabilities
      - name: Security audit
        run: npm audit --audit-level=moderate

      - name: Build
        run: npm run build

      - name: Test
        run: npm test
```

### GitHub Actions (pnpm)

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 10
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'pnpm'

      # pnpm auto-detects CI and uses --frozen-lockfile
      - name: Install dependencies
        run: pnpm install

      # Audit for known vulnerabilities
      - name: Security audit
        run: pnpm audit

      - name: Build
        run: pnpm build

      - name: Test
        run: pnpm test
```

### GitHub Actions (bun)

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: latest

      # Clean install with frozen lock file
      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Build
        run: bun run build

      - name: Test
        run: bun test
```

---

## Lock File Best Practices

1. **ALWAYS commit lock files to version control.**
   - Never add `package-lock.json`, `pnpm-lock.yaml`, or `bun.lock` to `.gitignore`.
   - Lock files ensure reproducible builds and are essential for security.

2. **Review lock file changes in PRs.**
   - Any PR that modifies a lock file should be reviewed carefully.
   - Look for unexpected URL changes, new packages, or integrity hash modifications.
   - Use lockfile-lint in CI to automate this for npm projects.

3. **Use a single lock file per project.**
   - Don't mix package managers. If you see both `package-lock.json` and `pnpm-lock.yaml`,
     decide on one and remove the other.

4. **Regenerate lock files periodically.**
   - Delete `node_modules` and the lock file, then reinstall to ensure the lock file
     reflects the current state of your dependencies.
   - But do this deliberately — don't let it happen automatically in CI.
