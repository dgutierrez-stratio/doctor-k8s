---
name: test-chart-pr
description: Manages the lifecycle of chart pull-request testing in keos-apps. PIN mode temporarily overrides a HelmRelease chart version to a PR build and opens a keos-apps PR. REVERT mode restores the original universe version placeholders once testing is complete. Always asks for explicit approval before any Git write operation.
---

# Test Chart PR Skill

## Purpose

Manage the full lifecycle of chart PR testing on a live cluster:

- **PIN mode** — override a HelmRelease chart version to a PR build and open a keos-apps PR for testing.
- **REVERT mode** — restore the original `${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}` placeholders once testing is done.

---

## Mode Detection

Determine which mode to run based on the user's request:

| User says | Mode |
|---|---|
| "test PR 175 for datamarket-agent", "pin chart to PR…", "set up chart PR test" | **PIN** |
| "revert the chart PR test", "rollback", "restore the chart version", "undo the pin", "testing is done" | **REVERT** |

If the intent is ambiguous, ask: `"Should I pin a chart PR for testing, or revert a previous pin?"`

---

## PIN Mode — Steps 1–8

### Step 1 — Parse Inputs

---

## Step 1 — Parse Inputs

Collect the following from the user's message:

| Input | Example | Notes |
|---|---|---|
| Chart PR URL | `https://github.com/Stratio/charts/pull/175/` | Any format is fine — extract the integer PR number |
| Chart name | `datamarket-agent` | Must match a directory under `keos-apps/components/` |

**Extract the PR number** from the URL. Accept any of these formats:
- `https://github.com/Stratio/charts/pull/175`
- `https://github.com/Stratio/charts/pull/175/`
- `https://github.com/Stratio/charts/pull/175/files`
- Just the number: `175`

**Validate the chart name** by checking that the directory exists:
```bash
ls /stratio/aws/flux/keos-apps/components/<chart-name>/
```

If the directory does not exist, list the available components and ask the user to pick the correct name:
```bash
ls /stratio/aws/flux/keos-apps/components/
```

---

## Step 2 — Compute the PR Version

Read the base version from the charts repository:

```bash
cat /stratio/aws/flux/charts/VERSION
```

Expected format: `<semver>-SNAPSHOT` (e.g. `15.1.0-SNAPSHOT`).

Build the PR version by inserting `PR<N>` before `-SNAPSHOT`:

```
<semver>-SNAPSHOT  →  <semver>-PR<N>-SNAPSHOT
```

**Example:** `15.1.0-SNAPSHOT` + PR `175` → `15.1.0-PR175-SNAPSHOT`

**Algorithm:**
1. Strip the trailing `-SNAPSHOT` suffix from the VERSION value.
2. Append `-PR<N>-SNAPSHOT`.

If the VERSION file does not end in `-SNAPSHOT`, treat the entire value as the base and append `-PR<N>-SNAPSHOT` anyway — and warn the user that the format looks unusual.

Present the computed version clearly before proceeding:

```
Chart:       datamarket-agent
PR:          #175  (https://github.com/Stratio/charts/pull/175)
Base version (charts/VERSION): 15.1.0-SNAPSHOT
PR version:  15.1.0-PR175-SNAPSHOT
```

---

## Step 3 — Locate the HelmRelease File

The canonical path is:

```
/stratio/aws/flux/keos-apps/components/<chart-name>/app/base/helm.yaml
```

Read the file and confirm:
1. A `HelmRelease` resource exists in the file.
2. The `spec.chart.spec.version` field is present.

Report the current value of `spec.chart.spec.version` to the user (e.g. `${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}` or a previously pinned value).

If the version is already pinned to a different PR version, warn the user:

```
⚠  The chart version is currently pinned to <current-value>.
   Replacing with <pr-version>. The previous pin will be lost unless
   you record it now.
```

---

## Step 4 — Branch Strategy (ask before touching Git)

Before making any changes, ask the user:

```
I will pin `<chart-name>` to version `<pr-version>` in keos-apps.

Branching options:
  [1] Create a new branch: test/chart-pr-<chart-name>-pr<N>  (recommended)
  [2] Use the current branch: <current-branch-name>

Which would you prefer? (1 or 2)
```

Determine the current branch name with:
```bash
git -C /stratio/aws/flux/keos-apps branch --show-current
```

**Wait for the user's response before making any file or Git changes.**

If the user chooses option 1, create the branch:
```bash
git -C /stratio/aws/flux/keos-apps checkout -b test/chart-pr-<chart-name>-pr<N>
```

If the branch already exists, add a numeric suffix (`-2`, `-3`, …) or ask the user to confirm overwriting.

---

## Step 5 — Apply the Version Pin

Edit the `version:` field in the HelmRelease file. The field to replace is the value of `spec.chart.spec.version`, regardless of its current content.

**Target line pattern** (the value may vary):
```yaml
      version: <anything>
```

**Replace with:**
```yaml
      version: <pr-version>
```

Use the Edit tool to make a precise, single-line replacement — do not reformat surrounding content.

After editing, read back the modified file and show the user the relevant diff block:
```
--- a/components/<chart-name>/app/base/helm.yaml
+++ b/components/<chart-name>/app/base/helm.yaml
@@ ... @@
-      version: ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}
+      version: 15.1.0-PR175-SNAPSHOT
```

**Ask for confirmation before committing:**

```
The file has been edited. Shall I commit this change and push the branch?
(yes / no — answering "no" leaves the file edited locally without committing)
```

---

## Step 6 — Commit

On explicit user approval, create the commit:

```bash
git -C /stratio/aws/flux/keos-apps add components/<chart-name>/app/base/helm.yaml
git -C /stratio/aws/flux/keos-apps commit -m "$(cat <<'EOF'
test(<chart-name>): pin chart version to PR<N> build for testing

Temporarily overrides the chart version to <pr-version> so that
https://github.com/Stratio/charts/pull/<N> can be validated on a live
cluster. Revert this commit once testing is complete.

Chart:   <chart-name>
PR:      https://github.com/Stratio/charts/pull/<N>
Version: <pr-version>
EOF
)"
```

---

## Step 7 — Push and Open Pull Request

**Ask for confirmation before pushing:**

```
Commit created. Shall I push the branch and open a pull request in keos-apps?
(yes / no)
```

On approval:

```bash
git -C /stratio/aws/flux/keos-apps push -u origin test/chart-pr-<chart-name>-pr<N>
```

Then open a PR with `gh`:

```bash
gh pr create \
  --repo Stratio/keos-apps \
  --base main \
  --head test/chart-pr-<chart-name>-pr<N> \
  --title "test(<chart-name>): pin chart to PR<N> for cluster testing" \
  --body "$(cat <<'EOF'
## Purpose

Temporarily pins the `<chart-name>` HelmRelease to chart version `<pr-version>` so that the changes in https://github.com/Stratio/charts/pull/<N> can be validated on a live cluster.

## Change

| Field | Before | After |
|---|---|---|
| `spec.chart.spec.version` | `${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}` | `<pr-version>` |

## Cleanup

**This PR must be closed or reverted once testing is complete.** Do not merge into main.

🤖 Generated with [Claude Code](https://claude.com/claude-code) via `test-chart-pr` skill
EOF
)"
```

Return the PR URL to the user.

---

## Step 8 — Post-Creation Summary

Print a concise summary:

```
✓  Chart PR test setup complete
   Chart:        <chart-name>
   Chart PR:     https://github.com/Stratio/charts/pull/<N>
   Version pin:  <pr-version>
   keos-apps PR: <pr-url>

⚠  Remember to close or revert this PR once chart testing is done.
   The version pin must not reach keos-apps main branch.
```

---

## Safety Rules (PIN mode)

- **Never skip the confirmation prompts** in Steps 4, 5, and 7. Each Git action requires its own explicit approval.
- **Never push to `main`** in keos-apps. Always use a dedicated branch.
- **Do not modify any overlay files** — only `app/base/helm.yaml`. Overlays inherit the base version.
- If anything looks unexpected (missing file, unexpected version format, non-standard directory layout), stop and describe the situation to the user before proceeding.

---

## REVERT Mode

Triggered when the user signals that testing is complete and they want to restore the original universe version placeholders.

### Revert Step 1 — Identify the Chart

Collect the chart name from the user's message. If not provided, ask:

```
Which chart should I revert? (e.g. datamarket-agent)
```

Validate the chart name:
```bash
ls /stratio/aws/flux/keos-apps/components/<chart-name>/
```

### Revert Step 2 — Inspect the Current State

Read the current `spec.chart.spec.version` value from the HelmRelease:

```bash
# Read the file
cat /stratio/aws/flux/keos-apps/components/<chart-name>/app/base/helm.yaml
```

Classify the current version:

| Current value | Classification |
|---|---|
| Matches `X.Y.Z-PRNN-SNAPSHOT` | **Pinned to PR build** — safe to revert |
| `${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}` | **Already restored** — nothing to do |
| Any other value | **Unknown pin** — warn the user and ask for confirmation before proceeding |

If already restored, report:

```
✓  <chart-name> is already using the standard universe version placeholders.
   No changes needed.
```

Otherwise, present the plan:

```
Current version pin:  <current-value>
Will be restored to:  ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}

File: keos-apps/components/<chart-name>/app/base/helm.yaml
```

### Revert Step 3 — Check for an Open keos-apps PR

Look up any open PR on the test branch:

```bash
gh pr list \
  --repo Stratio/keos-apps \
  --head test/chart-pr-<chart-name>-pr<N> \
  --state open \
  --json number,title,url
```

If the PR number is not known (user didn't provide it), try to infer it from the current version pin (e.g. `15.1.0-PR175-SNAPSHOT` → PR 175) and search for branch `test/chart-pr-<chart-name>-pr175`.

If an open PR is found, include it in the plan summary:

```
Open keos-apps PR: #<pr-number> — <title>
                   <pr-url>
This PR will be closed after the revert commit is pushed.
```

If no open PR is found, note it and continue.

### Revert Step 4 — Confirm Before Acting

Present the complete revert plan and ask for a single confirmation:

```
Revert plan for <chart-name>:

  1. Edit keos-apps/components/<chart-name>/app/base/helm.yaml
       version: <current-value>
     → version: ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}

  2. Commit on branch: <branch-name>
     Message: "revert(<chart-name>): restore universe version placeholders after PR<N> test"

  3. Push the branch.

  4. Close keos-apps PR #<pr-number>  ← only if an open PR was found

Shall I proceed? (yes / no)
```

**Wait for explicit approval before any file or Git change.**

### Revert Step 5 — Apply the Restore

Edit the `version:` field back to the standard placeholders:

**Replace:**
```yaml
      version: <pr-version>
```

**With:**
```yaml
      version: ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}
```

Show the diff:

```
--- a/components/<chart-name>/app/base/helm.yaml
+++ b/components/<chart-name>/app/base/helm.yaml
@@ ... @@
-      version: <pr-version>
+      version: ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}
```

### Revert Step 6 — Commit and Push

```bash
git -C /stratio/aws/flux/keos-apps add components/<chart-name>/app/base/helm.yaml
git -C /stratio/aws/flux/keos-apps commit -m "$(cat <<'EOF'
revert(<chart-name>): restore universe version placeholders after PR<N> test

Removes the temporary chart version pin (<pr-version>) introduced for
testing https://github.com/Stratio/charts/pull/<N> and restores the
standard universe version substitution variables.

Chart:   <chart-name>
PR:      https://github.com/Stratio/charts/pull/<N>
EOF
)"
git -C /stratio/aws/flux/keos-apps push
```

### Revert Step 7 — Close the keos-apps PR (if applicable)

If an open keos-apps PR was found in Revert Step 3:

```bash
gh pr close <pr-number> \
  --repo Stratio/keos-apps \
  --comment "Testing complete. Chart version pin reverted — closing this PR."
```

### Revert Step 8 — Summary

```
✓  Chart PR test reverted
   Chart:          <chart-name>
   Removed pin:    <pr-version>
   Restored to:    ${STRATIO_UNIVERSE_VERSION}${STRATIO_UNIVERSE_PRERELEASE_SUFFIX}
   Revert commit:  <short-sha>
   keos-apps PR:   closed (#<pr-number>)  ← or "no open PR found"
```

---

## Safety Rules (REVERT mode)

- **Always confirm before reverting** — show the full plan and wait for a single "yes" before touching files or Git.
- **Never revert if the version is not a recognisable PR pin** without explicit user confirmation — an unknown value may have been set intentionally.
- **Never push to `main`** — the revert commit goes to the same test branch (or a new branch if the test branch no longer exists); a fresh PR is not required for a revert that simply closes the original PR.
