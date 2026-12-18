# Workflow

`main` is protected: nobody pushes to it directly. Every change goes through a branch and a pull request.

1. Start from an up-to-date main:
   `git switch main && git pull`
2. Create a branch for one feature or fix:
   `git switch -c feature/<short-name>` (or `fix/…`, `ci/…`, `docs/…`)
3. Commit and push: `git push -u origin feature/<short-name>`
4. Open a pull request into `main`. CI (site check, secret scan) must pass.
5. Merge with **Squash and merge**, so each feature is one clean commit on main. The branch is deleted automatically.
6. After the merge, the **Deploy site** workflow checks again and publishes to GitHub Pages.

## Rollback
Revert the merge commit on a new branch and open a PR, or re-run the last good deploy from the Actions tab.
