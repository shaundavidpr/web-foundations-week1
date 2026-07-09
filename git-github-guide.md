# Core Git Concepts 
## What is version control, and why is it essential in software development?
- Version control is a system that tracks the changes of files over time, so you can see exactly who changed what, when, and why and it lets you go back to any previous state if needed. It's most commonly used for code, but it also works for any set of files.
- It is essential for various number of reasons:
  
   - Used for history and accountability.
   - Used as a safety net to revert back to previous versions if any mistakes have been made.
   - To ensure collaboration is at scale and over writes, etc can be avoided when multiple work on same projects.
   -  Enables modern workflows.

## What kind of problems does version control solve?
- Version contol helps to track changes over time.
- Helps in rollback and recovery.
- It backups everything so it prevents loss of files or data.
- It helps avoid conflicts during collaborations.
- Branching allows multiple people work together without stepping over others work and allows combining everything together.
- Enables automation

## What is Git and why do developers use it?
- Git is distributed version control system.
- It is tool for version control.
- It is the major tool today that is standard for source control.
- Git contains functions like repository, fork, pull, push, remote, commit, branch, merge, clone, etc.
- Developers use github because:

    - It is distributed
    - Fast
    - Cheap and easy
    - Data Integrity
    - Resilience
    - Industry standard

## What is GitHub and how is it different from Git?
- GitHub is a cloud-based hosting platform for Git repositories.
- It stores our repos on remote servers and its a web based platform. 
- GitHub is just one (very popular) choice of where to host your Git repos, not a required part of using Git.
- Take the difference of git and github as like a tool and service.
- Git is a version control system whereas github is a hosting service or platform for git.

## What are the benefits of using version control in solo and team projects?

1. Safety net

- Solo: Experiment freely, revert if any issues.

- Team: Multiple people can experiment without risking loss.

2. History tracking

- Solo: Remember why you made past changes.

- Team: Know who changed what and why, for accountability.

3. Backup

- Solo: Protects your work if your machine fails.

- Team: Every member has a full copy.

4. Rollbacks & debugging

- Solo: Undo your mistakes easily.

- Team: Find and fix bugs introduced by anyone, quickly.

5. Parallel work 

- Solo: Try multiple ideas side by side.

- Team: Many people work on different features simultaneously without conflicts.

6. Structured workflow

- Solo: Clean release history and automated testing.

- Team: Keep quality high across contributors.

## What is a remote repository?
- A remote repository is a version of a Git repository hosted on a server like github rather than on your computer.
- The remote repo is the shared version that ties everyone's work together.

## What is a branch?
- A branch is like a separate independent line of development which helps us work on a specific part of project without affecting any other parts or the main codebase until we are ready to merge it back.
- Without branches, everyone would be editing the same single line directly with half-finished features or risky experiments would sit right alongside stable code. 
- Branches solve this by letting you isolate work until it's ready.

## Why do developers create feature branches instead of committing directly to main?
- Developers use feature branches instead of committing directly to main because main is the stable, working version everyone relies on, and pushing unfinished or risky changes straight to it could break things for the whole team.

-  Working on a separate branch lets you build, fix, or experiment safely and if it doesn't work you just delete the branch and main stays untouched.
 
- It also lets multiple people work on different features at once without conflicts.

## What is a pull request and why is it used in collaborative development?

- A pull request is a way to ask teammates to review your code before it gets merged into main.
- It lets others check for bugs, suggest changes and run automated tests first so issues or unfinished ends up in the main codebase.
-  It also keeps a record of what changed and why so the team stays on the same page. 

