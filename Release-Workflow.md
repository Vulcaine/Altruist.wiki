# 🧭 Development & Release Workflow

Welcome to the project's release workflow guide! This page outlines the structured Git workflow used for staging, releasing, and maintaining consistency across modules.

---

## 📁 Branch Structure
- `main` — Production-ready code. Only updated via Release PRs.
- `staging` — Integration branch for all development PRs. Code is tested and accumulated here.
- `feature/*`, `fix/*` — Contributor branches for new features, fixes, or improvements.

---

## 🔄 Development Workflow
### 1. Work on Your Feature
```bash
git checkout -b feature/my-cool-change
```
- Develop your feature or fix.
- Push changes and open a Pull Request targeting `staging`.
- Get review, make necessary updates, and merge into `staging` once approved.

### 2. Accumulate Changes in staging
- All new work and patches go through `staging` first.
- CI/CD, tests, and integration checks happen here.
- You can freely QA the upcoming release from this branch.

---

⚠️ FOR OWNERS ONLY ⚠️

---

### 3. Trigger a Release (done by owners)
When it's time to push to production:
- Open a PR into staging that:
- - Bumps the module version
- - Finalizes any remaining release changes
- Merge this version bump PR into staging.

### 4. Use the "Create Release PR" GitHub Action (done by owners)
- Trigger the “Create Release PR” GitHub action.
- It creates a Release Pull Request targeting main, pulling the latest from staging.
- This PR represents the official release.

### 5. Merge Release PR into `main` (done by owners)
- Review the release PR (auto-generated)
- Merge it into `main`
- This marks the version as released

### 6. Post-Release Module Sync (done by owners)
- After merging to main, a final auto-generated PR will:
- - Update all relevant module versions to reflect the latest release
- Merge this PR into main as well to complete the release cycle.

# Summary Flow
```
[feature/*] ───▶ [staging] ──▶ [Create Release PR Action] ──▶       [main]
                             └───▶ [Post-release version bump PR] ─▶ [main]
```
# 🧼 Best Practices
- Keep PRs focused and descriptive.
- Always branch off staging unless you're doing hotfixes.
- Never push directly to main or staging.
- Use the release GitHub Actions — they are required for version tracking.

