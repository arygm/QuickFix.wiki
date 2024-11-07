# How to Make a Pull Request (PR)

This guide explains how to create a pull request (PR) in a Git repository when you don't have direct push access to the `main` branch.

## Steps to Make a Pull Request

### 1. Create a New Branch
You should always create a new branch when working on changes. This helps keep your work organized and separated from the main codebase.

```bash
# Create and switch to a new branch
git checkout -b feature-branch-name
```

Replace `feature-branch-name` with a descriptive name for your branch (e.g., bugfix/login-error, feature/add-dark-mode).


### 2. Make Your Changes
Now, modify the code as necessary to add your new feature or fix a bug.

### 3. Stage and Commit Your Changes
After making your changes, you need to stage and commit them. There are several ways to do this depending on how you'd like to handle staging.

#### Option 1: Commit All Tracked Changes
If you want to commit all changes to already tracked files (files that are already in the Git repository):

```bash
# Automatically stage all tracked files and commit
git commit -a -m "Description of changes"
```
This option stages and commits in one step but only applies to files already tracked by Git.

#### Option 2: Manually Stage and Commit Specific Changes
If you want more control over which files or changes get committed, manually stage them first, then commit:

```bash
# Stage all changes (both tracked and untracked files)
git add .

# Commit staged changes
git commit -m "Description of changes"
```

#### Option 3: Selectively Commit Changes with Interactive Mode
If you want to review each change and commit selectively:

```bash
# Open an interactive prompt to choose specific changes to commit
git commit -p
```

This allows you to choose which chunks of changes to include in your commit.


### 4. Push the Changes to the Remote Repository
After committing your changes, push the branch to the remote repository:

```bash
# Push your branch to the remote repository
git push origin feature-branch-name
```
### 5. Create a Pull Request on GitHub
Now that your branch is pushed to the remote repository, you can create a pull request:

Go to the repository on GitHub (or your Git hosting platform).
You should see an option to compare and create a pull request from your branch. Click on Compare & pull request.
Alternatively, go to the Pull Requests tab and click New pull request.

### 6. Compare Branches and Submit
On the pull request page:

Base: Select main (or the default branch of the repository).
Compare: Select your branch (feature-branch-name).
Add a title and description for your PR, explaining what changes were made, why they were needed, and how they can be tested.

### 7. Wait for Review
Once your PR is submitted, it will go through a review process. Reviewers might:
- Approve the PR.
- Request changes or additional clarifications.

### 8. Make Revisions (If Requested)
If changes are requested, make the revisions locally. Then, stage and commit them, and push the updated branch:

```bash
# After making new changes
git add .
git commit -m "Addressed PR feedback"
git push origin feature-branch-name
```
Your PR will be automatically updated with the new changes.


### 9. PR Merged!
Once your PR is approved, the repository maintainers will merge it into the main branch. You will receive a notification when the merge is complete.

### 10. Clean Up Local Branch
After your PR has been merged, you can clean up the local branch:

```bash
# Switch to main branch
git checkout main

# Pull the latest changes from the remote main branch
git pull origin main

# Delete your feature branch locally
git branch -d feature-branch-name
```
### Bonus: Fixing Up Commits with git rebase -i

To clean up your commit history by combining or editing commits, git rebase -i (interactive mode) is extremely helpful. Here's a step-by-step guide with a visual example:

Run `git rebase -i <base-commit>`, where `<base-commit>` is the commit before the series you wish to modify:

```bash
git rebase -i HEAD~3
```
Your default text editor will open with a list of commits:

```sql
pick a1b2c3 Initial commit
pick d4e5f6 Added feature X
pick g7h8i9 Fixed typo in feature X
```
To merge the g7h8i9 (typo fix) into d4e5f6 (the feature commit), change `pick` to `fixup` or `f`:

```sql
pick a1b2c3 Initial commit
pick d4e5f6 Added feature X
fixup g7h8i9 Fixed typo in feature X
```
Save and close the editor. Git will reapply the commits, squashing g7h8i9 into d4e5f6.

##### Note
Git may automatically open a `Vim`, `Vi` or `Neovim` environment for you to edit your commits. Just press `I` on your keyboard to be able to edit text as you normally would and when you are done press `ESC` and write `wq` which stands for "write quit"

If there are conflicts, resolve them and run:

```bash
git rebase --continue
```
Once done, your commit history will look like this:

```sql
a1b2c3 Initial commit
d4e5f6 Added feature X (with typo fix included)
```
This way, your history remains clean and logical, with no separate "fix" commits cluttering the log.

##### Note
After doing fixing up your commits do not forget to `push` otherwise these changes will not be taken into account!

More often than not it is expected to run
```bash
git push --force
```
instead of a traditional `git push`