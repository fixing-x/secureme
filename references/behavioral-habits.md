# Behavioral Security Habits Reference

## Table of Contents

1. [Stop Blindly Updating Everything](#stop-blindly-updating)
2. [Use Fewer Packages](#use-fewer-packages)
3. [Pin Exact Versions](#pin-exact-versions)
4. [LLM-Specific Habits](#llm-specific-habits)
5. [Common Packages to Replace with Native Code](#packages-to-replace)
6. [Dev Container Hardening](#dev-container-hardening)

---

## Stop Blindly Updating Everything

Running `npm update` or `pnpm update` to update every dependency at once is exactly what
attackers are hoping for. A compromised package that slips into a batch update goes unnoticed.

### Better approach:

1. **Update one dependency at a time.** Understand why you're updating it.
2. **Check the changelog.** Does the update include security fixes? New features you need?
   Or is it just a routine bump?
3. **Review the diff.** For critical dependencies, look at what changed between versions.
4. **Test after each update.** Don't batch updates — if something breaks, you won't know
   which update caused it.

### Tools for safe updates:

```bash
# See which packages are outdated
npm outdated
pnpm outdated
bun outdated

# Update a single package deliberately
npm install express@4.19.2 --save-exact
pnpm add express@4.19.2
bun add express@4.19.2
```

---

## Use Fewer Packages

Every dependency is another attack surface. Not just the package itself — but every
dependency OF that dependency. Supply chain attacks most commonly spread through transitive
dependencies that nobody is watching.

### Ask these questions before adding a dependency:

1. **Can this be done with native JavaScript/Node.js APIs?**
   - `fetch()` is built-in — do you need axios?
   - `Array.prototype.map/filter/reduce` — do you need lodash?
   - `crypto.randomUUID()` — do you need uuid?

2. **Can an LLM write this for you?** In the age of agentic coding, having an AI write
   a small utility function is often better than importing a package with dozens of
   transitive dependencies.

3. **How many transitive dependencies does this pull in?**
   ```bash
   # Check before installing
   npm info some-package dependencies
   
   # See the full dependency tree
   npm ls --all
   pnpm ls --depth=Infinity
   ```

4. **Is this package actively maintained?**
   - Check the last publish date
   - Check GitHub issues/PRs
   - Check if the maintainer is responsive

---

## Pin Exact Versions

By default, npm adds dependencies with a `^` (caret) range, which allows minor and patch
updates. This means running `npm install` on different machines at different times can pull
different versions.

### Use exact versions:

```bash
# npm: use --save-exact or set it in .npmrc
npm install express@4.19.2 --save-exact

# .npmrc
save-exact=true

# pnpm: uses exact versions by default
pnpm add express@4.19.2

# bun: uses exact versions by default
bun add express@4.19.2
```

### What this looks like in package.json:

```json
{
  "dependencies": {
    "express": "4.19.2",      // ✅ Exact — upgrade is a deliberate choice
    "express": "^4.19.2",     // ❌ Range — could auto-upgrade to 4.20.0
    "express": "~4.19.2",     // ❌ Range — could auto-upgrade to 4.19.3
    "express": "*"            // ❌❌ DANGEROUS — could install any version
  }
}
```

### Important caveat:

Pinning exact versions only locks YOUR direct dependencies. Your dependencies' dependencies
still use THEIR own ranges. This is why Layer 1 (release age gating / cooldown) is essential —
it catches newly published malicious versions even in transitive dependencies.

---

## LLM-Specific Habits

These habits are specifically for AI agents interacting with package managers:

### 1. Never install unnecessary packages

When an LLM suggests a solution, it should prefer:
1. Native APIs and built-in modules first
2. Small utility functions written by the LLM
3. Existing dependencies already in the project
4. New packages only as a last resort

### 2. Never bypass security silently

If an LLM needs to bypass a security setting (like the cooldown period), it MUST:
1. Tell the user what it's doing
2. Explain why it needs to bypass
3. Get explicit confirmation before proceeding

### 3. Warn about npx/bunx

These tools bypass the publish-time-gate setting. When using them:
1. Explicitly tell the user that npx/bunx doesn't respect the cooldown
2. Prefer specifying an exact version: `npx package@1.2.3`
3. Consider alternative approaches that don't require npx

### 4. Check package names carefully

Before installing, verify:
- The package name is spelled correctly
- It's not a typosquat (e.g., `expres` instead of `express`)
- It's the official package (not a similarly-named fork)

### 5. Respect existing security config

When modifying project files:
- Never remove security settings from `.npmrc`, `pnpm-workspace.yaml`, or `bunfig.toml`
- Never remove `trustedDependencies`, `onlyBuiltDependencies`, or allowlists
- Never change `ignore-scripts=true` to `false`
- Never remove lockfile-lint or audit steps from CI

---

## Common Packages to Replace with Native Code

These packages are commonly installed but can be replaced with built-in functionality:

| Package | Native Alternative | Notes |
|:--|:--|:--|
| `axios` | `fetch()` | Built into Node.js 18+ and all modern browsers |
| `node-fetch` | `fetch()` | Same — no longer needed in Node.js 18+ |
| `lodash` | Native array/object methods | `map`, `filter`, `reduce`, `Object.assign`, etc. |
| `uuid` | `crypto.randomUUID()` | Built into Node.js 19+ and all modern browsers |
| `moment` | `Intl.DateTimeFormat`, Temporal API | Moment is deprecated; use native APIs |
| `date-fns` | `Intl.DateTimeFormat`, Temporal API | Often overkill for simple formatting |
| `rimraf` | `fs.rm(path, { recursive: true })` | Built into Node.js 14+ |
| `mkdirp` | `fs.mkdir(path, { recursive: true })` | Built into Node.js 10+ |
| `glob` | `fs.glob()` (Node.js 22+) | Experimental but available |
| `dotenv` | `--env-file` flag (Node.js 20+) | Use `node --env-file=.env app.js` |
| `chalk` | `util.styleText()` (Node.js 21+) | Basic terminal coloring built-in |
| `is-odd`, `is-even` | `n % 2 === 1` | Seriously, don't install these |
| `left-pad` | `String.prototype.padStart()` | Built into ES2017 |

---

## Dev Container Hardening

The ultimate protection is running all development inside a hardened container. This way,
even if a malicious package executes code, it's sandboxed and can't access your host system.

### Options:
- **VS Code Dev Containers** — Uses Docker to create isolated development environments
- **GitHub Codespaces** — Cloud-hosted dev containers
- **Docker-based development** — Manual Docker setup for development

### Trade-off:
Dev containers provide the strongest isolation but add complexity and can slow down
the development workflow. For most developers, the 7 layers of defense described in
this skill are sufficient. Dev containers are recommended for:
- High-security projects (financial, healthcare, government)
- Projects that install many third-party packages
- Open-source projects that receive external PRs
