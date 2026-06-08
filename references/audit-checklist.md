# Security Audit Checklist Reference

When encountering an existing JavaScript/TypeScript project, run through this checklist
to identify and fix security gaps. This should be done proactively — don't wait for the
user to ask for a security audit.

---

## Step 1: Detect Package Manager

Check for these files in the project root:

| File Found | Package Manager | Lock File |
|:--|:--|:--|
| `package-lock.json` | npm | `package-lock.json` |
| `pnpm-lock.yaml` | pnpm | `pnpm-lock.yaml` |
| `bun.lock` or `bun.lockb` | bun | `bun.lock` |
| `.npmrc` only | npm (likely) | Check for lock file |
| `pnpm-workspace.yaml` | pnpm | `pnpm-lock.yaml` |
| `bunfig.toml` | bun | `bun.lock` |

If multiple lock files exist, this is a red flag — the project may have mixed package
manager usage. Recommend consolidating to a single package manager (preferably pnpm).

---

## Step 2: Audit Config Files

### For npm projects (.npmrc)

Check for these settings. If missing, ADD them:

```
✅ publish-time-gate=7          → If missing, ADD IT
✅ ignore-scripts=true           → If missing, ADD IT (CRITICAL)
✅ allow-git=none                → If missing, ADD IT
✅ save-exact=true               → If missing, ADD IT
✅ package-lock=true             → If missing, ADD IT
```

### For pnpm projects (pnpm-workspace.yaml)

```
✅ publishTimeGate: 10080       → If missing, ADD IT (default is 1440, increase to 10080)
✅ blockExoticSubdependencies   → If missing, ADD IT
✅ trustPolicy: noDowngrade     → If missing, ADD IT
✅ onlyBuiltDependencies        → If missing, check if any packages need build scripts
```

### For bun projects (bunfig.toml)

```
✅ [install] publishTimeGate    → If missing, ADD IT
✅ [install] scripts = false    → If missing, ADD IT (for maximum security)
```

And in package.json:
```
✅ trustedDependencies          → If missing and build scripts are needed, ADD IT
```

---

## Step 3: Audit package.json

### Check for problematic dependency declarations:

```bash
# Look for Git-based dependencies (RED FLAG)
# These bypass the registry and can ship their own configs
grep -E '"git\+|"github:|"https://github' package.json

# Look for wildcard or very loose versions (RED FLAG)
# "*" or "latest" allow any version to be installed
grep -E '"\*"|"latest"' package.json

# Look for range prefixes (YELLOW FLAG - prefer exact)
# "^" and "~" allow automatic minor/patch updates
grep -E '"\^|"~' package.json
```

### Check for unnecessary dependencies:

Look for these commonly over-installed packages and suggest native alternatives:

| If you see... | Suggest instead... |
|:--|:--|
| `axios` or `node-fetch` | `fetch()` (built-in Node.js 18+) |
| `lodash` or `underscore` | Native array/object methods |
| `uuid` | `crypto.randomUUID()` (Node.js 19+) |
| `moment` | `Intl.DateTimeFormat` or Temporal API |
| `rimraf` | `fs.rm(path, { recursive: true })` (Node.js 14+) |
| `mkdirp` | `fs.mkdir(path, { recursive: true })` (Node.js 10+) |
| `dotenv` | `node --env-file=.env` (Node.js 20+) |
| `chalk` | `util.styleText()` (Node.js 21+) |
| `left-pad` | `String.prototype.padStart()` |
| `is-odd` / `is-even` | `n % 2` |

---

## Step 4: Audit Lock Files

### Is the lock file committed to version control?

```bash
# Check if lock file is in .gitignore (RED FLAG)
grep -E 'package-lock|pnpm-lock|bun.lock' .gitignore
```

If the lock file is gitignored, REMOVE it from .gitignore immediately.

### For npm projects: Is lockfile-lint installed?

```bash
# Check if lockfile-lint is a dev dependency
grep 'lockfile-lint' package.json
```

If not present, recommend adding it:
```bash
npm install --save-dev lockfile-lint
```

---

## Step 5: Audit CI Configuration

### Check for these anti-patterns:

| Anti-Pattern | Fix |
|:--|:--|
| `npm install` in CI | Replace with `npm ci` |
| `pnpm install` without `--frozen-lockfile` in CI | Add `--frozen-lockfile` (or rely on pnpm CI auto-detection) |
| `bun install` without `--frozen-lockfile` in CI | Add `--frozen-lockfile` |
| No `npm audit` or `pnpm audit` step | Add a security audit step |
| No lockfile-lint step (npm projects) | Add lockfile-lint validation |
| Cache not cleared after firewall tool install | Add cache clearing step |

### Check for CI files:

```
.github/workflows/*.yml    → GitHub Actions
.gitlab-ci.yml             → GitLab CI
Jenkinsfile                → Jenkins
.circleci/config.yml       → CircleCI
bitbucket-pipelines.yml    → Bitbucket Pipelines
.travis.yml                → Travis CI
```

---

## Step 6: Check for Firewall Tools

### Is Socket or mpq installed?

```bash
# Check for Socket CLI
which socket 2>/dev/null || npm list -g @socketsecurity/cli 2>/dev/null

# Check for mpq
which mpq 2>/dev/null || npm list -g mpq 2>/dev/null

# Check shell aliases
grep -E 'socket|mpq' ~/.zshrc ~/.bashrc 2>/dev/null
```

If neither is installed, recommend Socket Firewall as the first choice.

---

## Step 7: Audit Output Template

After running the audit, present findings in this format:

```markdown
## 🔒 SecureMe Security Audit Results

### Package Manager: [npm/pnpm/bun]

| Layer | Status | Action Needed |
|:--|:--|:--|
| 1. Release Age Gating | ✅/❌ | [what to do] |
| 2. Install Scripts | ✅/❌ | [what to do] |
| 3. Git Dependencies | ✅/❌ | [what to do] |
| 4. Trust Policy | ✅/❌/N/A | [what to do] |
| 5. Firewall Tool | ✅/❌ | [what to do] |
| 6. Lock File Security | ✅/❌ | [what to do] |
| 7. CI Clean Install | ✅/❌ | [what to do] |

### Additional Findings:
- [list any problematic dependencies]
- [list any unnecessary packages that could be replaced]
- [list any config issues]

### Recommended Actions:
1. [highest priority fix]
2. [second priority fix]
...
```
