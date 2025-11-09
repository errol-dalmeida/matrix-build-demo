# Matrix Build Demo (build-4417f17)

This repository demonstrates a GitHub Actions matrix build that produces artifacts for multiple variants.

## What this workflow does

- Runs a 3-variant matrix (Node.js 14, 16, 18)
- Each matrix job creates a small text artifact and uploads it with the name:
  `build-4417f17-v<variant>` (for example `build-4417f17-v14`)
- At least one step contains the identifier `matrix-4417f17`
- Artifacts are non-empty and visible in the Actions UI

## How to run

1. Push this repository to GitHub (e.g., `git push origin main`).
2. Go to **Actions** in the GitHub repo and select the workflow **Matrix Build with Artifacts**.
3. Trigger the workflow via push, PR, or the **Run workflow** button (workflow_dispatch).
4. After the run succeeds, open the workflow run → click any matrix job → **Artifacts** to download `build-4417f17-v14`, `build-4417f17-v16`, and `build-4417f17-v18`.

## Contact

If you have questions, email: errol.official22@example.com
