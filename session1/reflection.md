## (a) Why is commit history useful for software maintenance?

1. Commit history helps developers understand what changes were made to a software project.
2. It shows who made each change and when the change was made.
3. If a bug appears, developers can check previous commits to identify which change may have caused the problem.
4. For example, in my SCM repository, I can check the commit history to find when I added or modified the `notes.md` file.
5. This makes debugging and maintaining software easier.
## (b) What is the difference between Git and GitHub?

1. Git is a version control system used to track changes in files and manage project versions.
2. Git works on my local computer and allows me to create commits, branches and merge changes.
3. GitHub is an online platform used to host Git repositories and collaborate with other developers.
4. For example, `scm-lab-evidence` is my course repository on GitHub, while `skills-introduction-to-github` is another repository I used for the GitHub Skills exercise.
5. Git manages version history, while GitHub helps store and share repositories online.
## (c) What risk is reduced by using a branch and pull request instead of working directly on the main branch?

1. Using a separate branch reduces the risk of making mistakes directly in the main branch.
2. Developers can work on changes without affecting the main project.
3. A pull request allows other team members to review the changes before merging.
4. This helps identify errors and conflicts before they become part of the main branch.
5. It makes teamwork safer and helps maintain the quality of the project.
## (d) Which Git commands changed only my local computer and which changed GitHub?

1. Commands such as `git init`, `git add`, `git commit`, `git branch` and `git merge` changed or managed files and history on my local computer.
2. The `git clone` command downloaded a copy of the repository from GitHub to my computer.
3. The `git push` command uploaded my local commits to GitHub.
4. The `git pull` command downloaded and integrated changes from GitHub into my local repository.
5. These commands help me manage my local work and share updates with GitHub.
## Git Concepts Table

| Concept | Definition |
|---|---|
| Repository | A place where project files and their version history are stored. |
| Working Tree | The current files and folders in the project. |
| Staging Area | A place where changes are prepared before committing. |
| Commit | A saved record of changes in Git. |
| Branch | A separate line of development in a repository. |
| Merge | Combining changes from one branch into another. |
| Remote | A version of the repository stored on another server, such as GitHub. |
| Push | Uploading local commits to a remote repository. |
| Pull | Downloading and integrating changes from a remote repository. |
| Clone | Creating a local copy of a remote repository. |