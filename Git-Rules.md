A guide for using Git efficiently in a team environment 

Table of Contents
* [Making a Normal Commit](#making-a-normal-commit)
* [Branches](#branches)
* [Creating a New Branch](#creating-a-new-branch)
* [Making a PR](#making-a-pr)
* [Commit Messages](#Commit-Messages)

## Making a Normal Commit
When committing your code changes, ensure that your commit is clear, concise, and provides context for others on your team. Here's how to make a standard commit:

1. Stage your changes:
```
git add .
```
2. Commit your changes with a message that describes what was done, ideally (if possible) linking to an issue:
```
git commit -m "Fixed login bug (Bug #3)"
```
3. Till now your commits are local, to push them to the remote repository: 
```
git push origin Name-of-Branch
```

### Tips for Normal Commits:
- **Small, frequent commits** are better than large, infrequent ones. This helps with tracking progress and makes it easier to troubleshoot.
- **Describe the purpose** of the changes clearly in the commit message. Focus on what was changed, why it was done, and how it addresses the issue.
- **Avoid vague messages** like "fixed some bugs" or "updated code." Be as specific as possible.

## Branches
* `master` or `main`: Production-ready branch. Can only be merged to using the PR model. Only `develop` can be merged to `master`.
* `US-#`: Feature branches. Used to develop new features for the project. Please name it according to the User Story number.
* `BUG-#`: Used for bug fixing. Please name it according to the Bug number.

### Creating a New Branch
We will be basing all our branches from the `main` branch. 

1. Go to your `develop` branch:
```
git checkout main
```
2. Pull all changes that were made:
```
git pull
```
3. Create a new branch based off of `develop`:
```
git branch Name-of-Branch
Ex: Bug-1 , US-1
```
4. Go to your new branch and start working from there:
```
git checkout Name-of-Branch
Ex: git checkout Bug-1
```

## Making a PR
1. Go to our main repo page and click on: `New pull request`.
2. Select your source branch to your destination branch (unless you're doing a PR from `US-1` to `main`, you're always going to merge to `main` as your destination branch).
3. Set your PR description using this template:
```
Example PR description:
This PR references issue(s) #4
```
4. Fix any merge conflicts.
5. At least 1 teammate has to approve the PR before it gets merged.
6. Once merged, close your GitHub issue.

## Commit Messages
1. Always if possible mention the issue number correspanding to the commit you will make if possible by using 
```
git commit -m "Adding code for US: #4" 
```


