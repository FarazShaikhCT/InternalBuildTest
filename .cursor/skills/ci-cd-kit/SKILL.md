---
name: ci-cd-kit
description: >-
  Apply the RN DevOps kit. Integrate RN DevOps kit. Set up RN CI from the pipeline
  template. Triggered by "Apply the RN DevOps kit". Clones or updates
  codeandtheory/CursorReactNativeAgents, installs ci-cd kit, clones
  template-pipeline-react-native, runs Phases 0–8 via rn-devops-apply-kit.
metadata:
  kitGitRepo: git@github.com:codeandtheory/CursorReactNativeAgents.git
  kitGitHttps: https://github.com/codeandtheory/CursorReactNativeAgents.git
  kitGitBranch: main
  kitCacheDir: ~/.cache/CursorReactNativeAgents
  templateGitUrl: https://github.com/codeandtheory/template-pipeline-react-native.git
  templateGitSsh: git@github.com:codeandtheory/template-pipeline-react-native.git
---

# CI/CD Kit — RN DevOps integrator

User says: **Apply the RN DevOps kit** → refresh kit from GitHub first, then clone template and apply CI in one session.

Repo URL, branch, and template source: read `ci-cd/kit.config.json` in the cache after clone.

## Hard constraints

- **Phase 1 before any user question** (including first run).
- **Never** ask for a manual agents-repo path.
- **Shell-first** — Use `rsync`, `cp`, `python3`, and small `node` snippets. Do **not** bulk-read `.github/workflows/`, `node_modules/`, `ios/Pods/`, or coverage output.
- **Bootstrap / secrets** — Trust terminal output from `bootstrap_rn_workflow_ids.py` and `list_workflow_secrets.py`; do not open every modified YAML to verify.
- **Never** overwrite `src/` unless the user explicitly asks.
- **Phase 5.5 is mandatory** when `rn.yml` contains `android-perf`: use **AskQuestion** per `rn-devops-apply-kit` skill.

## Phase 0 — Workspace

Confirm `package.json` at workspace root. `APP_ROOT` = that directory.

## Phase 1 — Clone + install (no user input)

```bash
cd "$APP_ROOT"
CACHE="${HOME}/.cache/CursorReactNativeAgents"

if [[ ! -f "$CACHE/ci-cd/install/run-apply-ci-cd.sh" ]]; then
  git clone --depth 1 https://github.com/codeandtheory/CursorReactNativeAgents.git "$CACHE" \
    || git clone --depth 1 git@github.com:codeandtheory/CursorReactNativeAgents.git "$CACHE"
fi

bash "$CACHE/ci-cd/install/run-apply-ci-cd.sh" "$APP_ROOT"
```

Always refresh from GitHub — do not skip because the kit already exists in the app.

## Phase 2 — Resolve TEMPLATE_ROOT

Read `templateGitUrl` from `$CACHE/ci-cd/kit.config.json` (default below). Do **not** ask the user for this URL unless clone fails.

```bash
TEMPLATE_GIT_URL="https://github.com/codeandtheory/template-pipeline-react-native.git"
```

**Default (no path in user message):** shallow-clone from GitHub. Request **network** permissions for `git clone` if the sandbox blocks it.

```bash
TEMPLATE_CLONE_PARENT="$(mktemp -d)"
TEMPLATE_CLONE_DIR="${TEMPLATE_CLONE_PARENT}/template-pipeline-react-native"
git clone --depth 1 "${TEMPLATE_GIT_URL}" "${TEMPLATE_CLONE_DIR}"
export TEMPLATE_ROOT="${TEMPLATE_CLONE_DIR}"
test -d "${TEMPLATE_ROOT}/.github" && test -f "${TEMPLATE_ROOT}/SETUP_RN_DEVOPS_KIT.md"
```

On clone failure, stop with actionable guidance: private repo may need SSH (`git@github.com:codeandtheory/template-pipeline-react-native.git`), `gh auth login`, or a configured credential helper.

**Override only when explicit:** If the user message contains `PATH:` (trimmed path after `PATH:`) or `TEMPLATE_ROOT=`, skip clone and use that path (strip trailing slashes). Confirm with the same `test` checks above.

## Phase 3 — Execute rn-devops-apply-kit (Phases 0–8)

After `TEMPLATE_ROOT` is set, run **Phase 0** through **Phase 8** in one session. **Authoritative steps:** `./.cursor/skills/rn-devops-apply-kit/SKILL.md` in the target repo after Phase 0, or `${TEMPLATE_ROOT}/.cursor/skills/rn-devops-apply-kit/SKILL.md` before Phase 0.

### Phase 3.0 — Skill and rules on disk

From target repo root:

```bash
mkdir -p .cursor/skills .cursor/rules
rsync -a "${TEMPLATE_ROOT}/.cursor/skills/rn-devops-apply-kit/" "./.cursor/skills/rn-devops-apply-kit/"
rsync -a "${TEMPLATE_ROOT}/.cursor/rules/" "./.cursor/rules/"
```

Then **read once** `./.cursor/skills/rn-devops-apply-kit/SKILL.md` and follow it for Phases 1–8. Do not bulk-read `.github/workflows/`.

### Phases 3.1–3.8 (from rn-devops-apply-kit)

Execute exactly as documented in the skill:

| Phase | Summary |
| --- | --- |
| **1** | Preflight (`package.json`, valid `TEMPLATE_ROOT`). **AskQuestion** for Gemfile/Fastfile overwrite if `./Gemfile`, `./Gemfile.lock`, or `./fastlane/Fastfile` exist. |
| **2** | `rsync` `.github/` (with `--delete`), `.semgrep/`, `.cursor/` from `TEMPLATE_ROOT`; copy Gemfile/Fastfile per overwrite answer. |
| **3** | Merge `GITIGNORE_APPEND.txt` into `.gitignore` (line loop + `grep -qxF`). |
| **4** | Add missing CI scripts to `package.json` via skill heredoc. |
| **5** | `bootstrap_rn_workflow_ids.py --dry-run` then real run; honor user bootstrap flags if provided. |
| **5.5** | **Mandatory** when `android-perf` exists in `rn.yml`: **AskQuestion** for FPS target; run `configure_android_perf_fps.py` per skill. |
| **6** | `list_workflow_secrets.py --write GITHUB_SECRETS_CHECKLIST.md`. |
| **7** | If `expo` in `package.json`, run `assert_expo_native_dirs.sh`. |
| **8** | Handoff; commit/push only if `TARGET_REMOTE_URL` was provided; follow `.cursor/rules/git-rn-bootstrap.mdc` and `rn-devops-agent-playbook.mdc`. |

## Optional user inputs (never required for template URL)

- `TARGET_REMOTE_URL` — empty GitHub repo for commit + push after apply.
- Bootstrap CLI flags — only if dry-run detection is wrong (`--workspace`, `--scheme`, `--bundle-id-dev`, etc.).
- Deep link URL and `perf_settle_seconds` — or use Phase 5.5 AskQuestion per skill.

## Phase 4 — Cleanup and handoff

After **successful** Phase 8, if you used a temp clone:

```bash
rm -rf "${TEMPLATE_CLONE_PARENT}"
```

On **failure** after clone, leave `${TEMPLATE_CLONE_PARENT}` in place and report its path for debugging.

Always include in handoff:

- Bootstrap outcome and any flags used.
- Path to `GITHUB_SECRETS_CHECKLIST.md`.
- Android perf FPS choice and remaining app tasks if applicable.
- Manual follow-ups: Firebase, keystores, App Store Connect API key, Play service account, `EXPO_TOKEN` only for optional EAS workflows.
- Remind: secret values only in GitHub Actions settings, never committed.
