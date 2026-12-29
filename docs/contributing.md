The style of this git repository is Trunk-based development with short-lived branches.

Contributors should commit and push as often as possible because it reduces the chances of irreconcible git conflict.

Here is an example work flow:
```bash
# begin work by pulling from origin/main to prevent desynchronization
git pull --ff-only
# create new branch to work on, isolated from the main branch
git switch -c feature-branch
# Make changes
# Add new changes to feature branch
git add -A
# Commit on that feature branch
git commit -m "message"
# Switch back to main
git switch main
# Pull from remote origin main, which is the cannonical source of truth
git pull --ff-only
# return to the feature branch
git switch feature-branch
# rebase your feature on what you pulled from origin/main
# this may fail, see contingency below
git rebase main
# return to the local main branch
git switch main
# merge the feature branch
git merge --ff-only feature-branch
# push back to remote
git push
# delete the used-up feature branch
git branch -d feature-branch
```

If rebasing inside the feature branch on main with `git rebase main` failed, then there was a conflict. Either resolve the conflict without altering the main branch's history, or create a new feature branch that copies as much from the old feature branch as possible.
```bash
# if irreconcible conflict after git rebase main
git switch main
git switch -c feature-copy-branch
# Copy as much from the old feature branch as possible to the new
# Continue main git strategy with
git switch main
git pull --ff-only
git switch feature-copy-branch
git rebase main
git switch main
git merge --ff-only feature-branch
git push
git branch -d feature-branch
git branch -d feature-copy-branch
```