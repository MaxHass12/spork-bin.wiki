# General

- `git log` to see the previous commits
- `git status` to see the status of working repo, git repo and origin.
- `git branch` to see all branches

# To commit the changes in the working repo
- `git checkout <branch_name>` 
- `git status` to check the status of the branch and working repo before committing
- `git add -A`
- `git commit -m <meaningful_commit_message>`
- `git status` to check the status after committing

# To push the work to GitHub
- `git checkout <branch_you_want_to_push>`
- `git push` (For the first time, git will tell you instructions how to set up)

# To Work On a New Branch 
- `git checkout -b <new_branch_name>`

# To Work On an existing branch
- `git branch` to see all branches
- If the branch does not exist on local machine, then `git fetch -all` to get all remote branches to local machine
- Then `git branch -r` to see all branches
- `git checkout <existing_branch_name>` (without `origin/` in the front of the branch name`

# Clean git mess-ups
- Commit frequently to make sure that you can immediately go back to working state if anything gets messed up
- To go back to the previous commit 
(_Exercise Extreme Caution as the following steps are destructive_)
1. `git clean -ndf` to see which untracked files and directory will be removed made since the last commit.
2. `git clean -df` to remove untracked files and directory made since the last commit.
3. `git checkout -f` to remove changes made in tracked files since the last commit.
- Use either of the 2 or 3 or both (as necessary) to move back to current working commit.
- If you want to move to a specific commit other than the current commit, then `git reset --hard <commit_id>`. If you need to do this often, then you should calm down and think for a sec before committing.

# To Merge your branch you `pre-main`
- `git checkout pre-main` to move to `pre-main`
- `git pull` to get local `pre-main` in sync with remote
- `git checkout `<your_exisitng_branch>` to move to your branch
- `git status` to ensure that all changes are committed, if not then commit them
- `git merge pre-main` To get `your_existing_branch` up to date with `pre-main`
- If there are any merge conflicts in the above step then solve them
- `git push` to get remote branch up to date with your local branch
- `git checkout pre-main` to switch to `pre-main`
- `git merge <your_existing_branch>`
- Test that everything is working as expected
- `git push` to update remote `pre-main`
- Then move to working branch to avoid accidentally directly working on `pre-main`

# To Merge `pre-main` to `main`
- The `main` branch should be protected and only changeable through PR from `pre-main`
- Generate a PR from GitHub.com

# Various Tips
- If you delete files locally and push to GitHub, the files won't be removed unless removed from tracking. To do this: `git rm <file-path>`. If that doesn't do it, you may also need to remove from the cache `git rm <file-path> --cached`