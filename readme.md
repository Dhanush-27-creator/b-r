\# Git Branching \& Pull Request Practice



This repository demonstrates a complete Git workflow including:



\- Creating feature branches

\- Merging branches

\- Handling merge conflicts

\- Creating Pull Requests

\- Resolving conflicts manually

\- Cleaning up merged branches



---



\## Branch Structure Used



\- main → Stable branch

\- login-feature → Feature branch with 2 commits

\- login-feature07 → Another feature branch with 1 commit



---



\## Workflow Followed



1\. Created main branch

2\. Created feature branches from main

3\. Made independent commits in feature branches

4\. Created Pull Requests to main

5\. Handled merge conflicts

6\. Merged branches into main

7\. Deleted merged feature branches



---



\## Git Commands Used



\### Create Branch

git checkout -b login-feature



\### Merge Branch

git merge login-feature



\### Rebase Branch

git rebase main



\### View Graph

git log --oneline --graph --all --decorate



\### Delete Branch

git branch -d login-feature



---



\## Conflict Resolution Example



When conflict occurred:



1\. Open conflicted file

2\. Remove conflict markers:

&nbsp;  <<<<<<< HEAD

&nbsp;  =======

&nbsp;  >>>>>>> main

3\. Keep required code

4\. git add .

5\. git commit



---



\## Key Learnings



\- Pull Requests depend on commit differences, not working directory status.

\- Branches can diverge when both move forward independently.

\- Rebase creates cleaner history.

\- Merge preserves history.



---



Author: Dhanush

