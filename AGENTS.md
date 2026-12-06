# Umbrella Workspace Agent Rules

This repository is a derived workspace index: `.gitmodules`, gitlinks, and submodule paths are outputs. Never hand-edit them, and never run `git submodule add` or `git mv` on a sync-owned path.

Archive, unarchive, privatize, publicize, rename, and delete through the `Repo admin` workflow. Never call `PATCH /repos/{owner}/{repo}` directly. The workflow dispatches `Sync workspace`, which opens a self-merging PR once `Validate` passes; no follow-up is needed.

If the sync refuses to remove a submodule because the repository list is not proven complete, that is the safety guard. Check the `Assert every installation covers all repositories` step; do not widen the App installation unless it is genuinely narrow.

Never commit credentials. `APP_ID` and `APP_PRIVATE_KEY` are repository secrets.

Use Conventional Commits, English, one logical change per commit. Changes go through a PR; `main` is protected and `Validate` is required.
