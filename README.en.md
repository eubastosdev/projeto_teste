[Português](README.md) · **English**

# Git and GitHub practice project

A repository for practicing Git and GitHub in a safe place, where mistakes are part of the process. There is no application here: the goal is to train the workflow used by development teams.

## What to practice

- Cloning and configuring a repository
- Creating branches and writing clear commits
- Opening and reviewing pull requests
- Resolving merge conflicts
- Organizing work with Issues and Projects

## Before you start

You need [Git](https://git-scm.com/downloads) installed, a GitHub account and a code editor such as VS Code.

## Workflow

If you do not have write access to this repository, **fork** it on GitHub first and, in step 1, replace `eubastosdev` with your username.

1. Clone the repository:

   ```bash
   git clone https://github.com/eubastosdev/projeto_teste.git
   cd projeto_teste
   ```

2. Create a branch for your change:

   ```bash
   git switch -c my-change
   ```

3. Edit the files and record the change:

   ```bash
   git add .
   git commit -m "Describe what changed"
   ```

4. Push the branch:

   ```bash
   git push -u origin my-change
   ```

5. Open a pull request on GitHub and wait for the review. If the repository is yours, merge it; if you used a fork, the maintainer will.

## Exercise: cause a conflict

1. Create two branches from `main`.
2. Change the same line of this README in each one, with different text.
3. Merge the first one into `main`.
4. Try to merge the second, resolve the conflict and finish the commit.

## Author

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
