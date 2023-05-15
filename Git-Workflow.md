## Git Workflow

Through the establishment of effective branching strategies, regular code reviews, and open channels for discussion, we have successfully ensured smooth code integration and a cohesive codebase. Our unwavering commitment to clear communication has fostered a harmonious workflow, allowing us to efficiently deliver high-quality results with minimal disruptions.

To contribute to this project, follow the steps below:

1. `git pull origin main` (updates local to latest version on main).
2. `git checkout -b [feature-branch-name]` (creates a local feature branch).
3. `git branch` (confirms current working branch).
4. `git merge main` to bring your branch up to date with main and handle any merge conflicts locally.
5. `git commit -m "message written in imperative (like a to-do, i.e. add file for landing page)"`.
6. `git push -u origin [feature-branch-name]` (or just `git push` if not first push from this feature branch).
7. On Github, create a pull request from main, resolve any merge conflicts, commit and push after resolving merge conflicts.
8. Assign someone to review your pull request.