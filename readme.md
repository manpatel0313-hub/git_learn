What is Git?
 - Version control?
 - Version 1 → Version 2 → Version 3 ( Git saves history )



What is GitHub?
- GitHub is a website/platform.

commands 
 -   git --version
git version 2.53.0.windows.2


Simple Flow
Working Directory → Staging Area → Commit
(Local Change)      (Staged)        (Saved in Git)


1. Local Changes (Working Directory)
These are changes you made in files but Git is NOT tracking them yet

2. Staged Changes (Staging Area / Index)
These are changes you told Git:

“Yes, include this in next commit”


git add .

git commit -m "added redme file"

checkout to man branch