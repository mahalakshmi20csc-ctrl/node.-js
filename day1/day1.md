Day 1 - Git and GitHub

1. What is Git?

Git is a Distributed Version Control System (DVCS).

It is used to track changes in files and manage source code.

2. What is GitHub?

GitHub is a web-based platform used to store, manage, and share code.

It helps developers collaborate on projects.

3. What is DVCS?

DVCS stands for Distributed Version Control System.

It allows every developer to have a complete copy of the project repository, including its history.

4. Advantages of DVCS over CVCS

1. Works Offline: Developers can work without an internet connection.
2. Faster Operations: Most operations are performed locally.
3. Better Backup: Every developer has a complete copy of the repository.
4. Easy Collaboration: Multiple developers can work together.
5. Supports Branching: Developers can create and manage multiple branches.

5. Git Workflow

Git workflow consists of four main stages:

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

Workflow Diagram

Working Directory
        |
        v
   Staging Area
        |
        v
 Local Repository
        |
        v
 Remote Repository

6. Git Commands with Examples

1. git add

Explanation: Adds files to the staging area.

Example:

git add file.txt

2. git commit

Explanation: Saves staged changes in the local repository.

Example:

git commit -m "Initial commit"

3. git restore

Explanation: Discards unstaged changes in a file and restores its previous version.

Example:

git restore file.txt

4. git rm --cached

Explanation: Removes a file from the staging area but keeps it in the working directory.

Example:

git rm --cached file.txt

5. git log

Explanation: Displays the commit history of the repository.

Example:

git log

6. git log --oneline

Explanation: Displays commit history in a short, one-line format.

Example:

git log --oneline

Conclusion

Git helps developers track changes, manage code, and collaborate efficiently. GitHub provides an online platform to store and share Git repositories.
