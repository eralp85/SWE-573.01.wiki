
***
**This page includes documentation for Git.**

The content is as follows:

1. Introduction to Git
2. Commands to Use
3. Summary of Useful Commands
4. References
***
# A COMMIT-ment to GIT
## Introduction 
**GIT** is a **distributed version control system** (**VCS**) or source control system that provides different users to operate and develop a project. Git facilitates collaboration and management of the project.

Git can be thought a snapshot program that takes snapshot of whole picture while allows photographers focus on the aim. Since the snapshots are all interrelated, photographers can make changes on the background or on the main frame. Each version of the picture is called a **COMMIT**.[2]

As commits are not necessarily arranged linearly, Git allows users to work on different lines of developments (=or on different pictures). These different lines are branches and they can be **MERGE**d or **DIVERGE**d.[3]

Git repository can oversee the work on various branches by keeping a list called, **HEADS**. Heads are the references to last commit on a ***BRANCH**. [4]
Cloned repository has a single branch head, which is named as **MASTER**. 

**TAGS**, on the other hand, are references to history of the project. [2] Tags points the same version of project while heads progressively tracks the changes in the source code. 

If the versions are colliding, it is possible to **SWITCH** to different version. 

However, since Kernel Developers are created Git, it is complicated and might cause problems. [1] 
Git commands and combination of operations allows users to work together while keeping the changes and the source file. 

Next Chapter briefly introduces the most common Git Commands.
 

## Commands to use [1,2,3,4]
**Init**:
Init command generates an empty repository with all subdirectories of objects, heads, tags and template files.

**Clone**:
As the command says by its name, this command copies a repository into a new directory. It further generates tracking branches for every related branch in the cloned repository. Default configuration can be used by initiating references to the remote branch heads by starting remote origin URL

**Add**: 
Add command renews the index by applying the existing content observed in the working tree. It also arranges the content stage for the next commit. 
Add can be used multiple times before a commit. It only adds the content of the specified file(s) at the time the add command is run.

**Status**:
The STATUS command is utilized to get a summary of files that have changed and staged for the next commit. 
In other words, status command indicates change between HEAD and index and between index and working tree files for each path. 

**Commit**: 
Commit command does what its already written to the repository and creates commit object, which has an ID. Afterwards, it put labels on in. 

Commit ID represent content + author + date + log + previous commit. Every ID is unique. Every commit is unique. Commits never change. Furthermore, commit command records changes to the repository.

**Diff**: 
Diff command shows what is in the disk and what’s in the repository.

**Branching**:
Since the repository is the whole project, branch is the version of a repository. Putting another way, branch in Git is an active pointer to one the commits. Default name of the branch is called master. Throughout the project, as developer making a commit master branch points to the last commit. For each commit, master branch moves.
However, Branching doesn't let developers to change between branches or put a forked history. For this reason, git branch is strongly tied with checkout and merge commands.[2]
 
**Checkout**:
Checkout commend is used to navigate through the branches of repository. It allows developers to change/switch the branches and checkout from current working directory. 

**Merge**:
As the name implies, merge command merges the branches.

**Push**:
Push command upload the remote repository with local repository. In other words, it synchronizes the content of the local work with remote repository.

**Pull**:
Pull command gets the changes in remote repository to local repository. In other words, it downloads content from remote repository into the local repository.  
 
## Summary of Useful Commands[2]:


**usage**: 
git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]

[--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           
[-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
           
[--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           
[--super-prefix=<path>] [--config-env=<name>=<envvar>]
           
<command> [<args>]

These are common Git commands used in various situations:


**To start a working area**:
 
   **clone**     
Clone a repository into a new directory

   **init**      
Create an empty Git repository or reinitialize an existing one

   **add**       
Add file contents to the index

   **mv**        
Move or rename a file, a directory, or a symlink

   **restore**   
Restore working tree files

   **rm**        
Remove files from the working tree and from the index

**To examine the history and state**:
   
   **bisect**
Use binary search to find the commit that introduced a bug

   **diff**
Show changes between commits, commit and working tree, etc
   
   **grep**
Print lines matching a pattern
   
   **log**
Show commit logs
   
   **show**
Show various types of objects
   
  **status**
Show the working tree status


**To grow, mark and tweak your common history**:
   
  **branch**
List, create, or delete branches
  
  **commit**
Record changes to the repository
 
   **merge**
Join two or more development histories together
 
   **rebase**
Reapply commits on top of another base tip
 
   **reset**
Reset current HEAD to the specified state
 
   **switch**
Switch branches
   
   **tag**
Create, list, delete or verify a tag object signed with GPG


**To collaborate**:
   
   **fetch**
Download objects and refs from another repository
   
   **pull**
Fetch from and integrate with another repository or a local branch
   
   **push**
Update remote refs along with associated objects


## References:

1-	Schwern, Michael G. Git For Ages 4 And Up. 2013 - https://youtu.be/1ffBJ4sVUb4 -.

2-	Git User Guide, 2022. https://git-scm.com/docs/user-manual/2.38.0, 

3-	Kulkarni, Kedar Vijay. A Step-by-Step guide to Git, 2018. https://opensource.com/article/18/1/step-step-guide-git

4-	About Git. 2022. https://docs.github.com/en/get-started/using-git/about-git

5-	Stackoverflow. What is the difference between repository and a branch in Git?. 2018. https://stackoverflow.com/questions/41398489/what-is-the-difference-between-repository-and-branch-in-git

6-	Faraday, Gwen. Git and GitHub for Beginners – Crash Course. 2020. https://www.youtube.com/watch?v=RGOj5yH7evk




