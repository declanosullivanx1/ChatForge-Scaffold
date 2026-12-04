# ChatForge Scaffold

Automated repository scaffolding and file export pipeline using LLM-generated bootstrap scripts and GitHub Actions.

## Overview

ChatForge Scaffold turns prompts from an LLM web chat interface into repeatable repository setup and file generation inside GitHub. Instead of manually creating directories and starter files or pasting large file trees by hand, you commit a bootstrap script and a GitHub Actions workflow, trigger the runner, and commit or export the generated project files.

## Key Concepts

* **LLM-generated bootstrap scripts:** Self-contained scripts (such as `scripts/bootstrap.sh` or `scripts/scaffold.py`) created in a web chat UI to generate folders, starter code, and configuration files.
* **Idempotent execution:** Scripts designed to run safely more than once without failing on existing directories or overwriting manual edits unexpectedly.
* **GitHub Actions as runner:** Workflows (`.github/workflows/*.yml`) that execute scripts, unpack archives, commit new files back to the repository, or package exports.
* **Export & artifact options:** Commit changes straight to a branch, open a pull request, upload downloadable artifacts via `actions/upload-artifact`, or attach bundles to a GitHub Release.

## End-to-End Workflow

* **Generate script and workflow in web chat:** Request a single self-contained bootstrap/scaffold script and matching GitHub Actions workflow, passing parameters via environment variables or workflow inputs when needed.
* **Add files to the repository:** Place the script (for example `scripts/bootstrap.sh`) and workflow (for example `.github/workflows/bootstrap.yml`) in the repo using Git or the GitHub web interface (`Add file` -> `Create new file`).
* **Trigger the workflow:** Open the **Actions** tab, select the workflow, and run it manually (`workflow_dispatch`) or configure automatic triggers (`push`, `pull_request`).
* **Review, export, and pull locally:** Inspect the generated commit, pull request, or downloadable workflow artifact, then run `git pull` locally to install dependencies and start coding.

## Example GitHub Actions Workflow

```yaml
name: Bootstrap Project Files

on:
  workflow_dispatch:
    inputs:
      project_name:
        description: "Optional project or service name"
        required: false
        default: "app"

permissions:
  contents: write

jobs:
  bootstrap:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run bootstrap script
        env:
          PROJECT_NAME: ${{ inputs.project_name }}
        run: |
          chmod +x ./scripts/bootstrap.sh
          ./scripts/bootstrap.sh

      - name: Commit generated files to repository
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add -A
          if ! git diff --staged --quiet; then
            git commit -m "chore: bootstrap project files"
            git push
          else
            echo "No new or changed files to commit."
          fi

      - name: Export generated files as artifact
        uses: actions/upload-artifact@v4
        with:
          name: bootstrapped-files
          path: |
            src/
            !**/node_modules/**
            !**/.venv/**

```

## Guardrails and Pitfalls

* **Set execute permissions:** Run `chmod +x ./scripts/bootstrap.sh` in the workflow step before executing shell scripts on Linux runners.
* **Respect branch protection:** Push to a feature branch or use a pull request action if direct pushes to protected branches are blocked.
* **Keep outputs consolidated:** Ask the LLM for a single script or encoded archive rather than dozens of separate code blocks to avoid missed or misplaced files.
* **Exclude build artifacts:** Keep `node_modules/`, `.venv/`, `dist/`, and temporary caches out of commits using `.gitignore` and artifact path exclusions.
* **Pin workflow actions:** Reference pinned versions (such as `@v4`) or commit SHAs for predictable workflow runs.
