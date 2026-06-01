# LenLearn

LenLearn is a new repository (initial commit only). There is no application source, package manifests, or service definitions yet.

## Cursor Cloud specific instructions

### Repository state

- **Contents today:** `README.md` only (project title). No `package.json`, `pyproject.toml`, `Makefile`, Docker Compose, or `.devcontainer/` configuration.
- **Branches:** `main` is the only branch on `origin`.

### Services

| Service | Status |
|--------|--------|
| Application / API | Not present in repo yet |
| Database | Not configured |
| Frontend dev server | Not configured |

When application code is added, update this section with how to start each required service (ports, env vars, and non-obvious startup caveats).

### VM toolchain (available without repo setup)

Cloud Agent VMs in this environment already provide:

- **Node.js** via nvm (v22.x) with `npm`, `pnpm`, and `yarn` on `PATH`
- **Python** 3.12
- **Rust** (`cargo` on `PATH`)
- **Git** with the workspace cloned at `/workspace`

No repository-specific dependency install is required until manifests are committed.

### Lint / test / run

There are no lint, test, or run scripts in the repository yet. After adding a stack (e.g. Node, Python, or Cloudflare Workers), document the canonical commands here and in the root `README.md`:

- Install: _TBD_
- Dev server: _TBD_
- Lint: _TBD_
- Test: _TBD_

### Update script behavior

The VM startup update script is intentionally minimal (`true`) because there are no lockfiles or install steps. When you add `package.json`, `pnpm-lock.yaml`, `requirements.txt`, or similar, change the update script to the appropriate install command (e.g. `pnpm install`) via **SetupVmEnvironment**.

### Secrets

None required for the current scaffold. Document any new secrets in the root README when integrations are added.
