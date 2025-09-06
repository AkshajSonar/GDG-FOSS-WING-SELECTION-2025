### Answer the following questions in you own words.

> It's not necessary that you havee to know and answer all the questions. Just answer the ones
> you know and write in your own words.

1. Give the difference between the remotes - upstream and origin - with an example.

You answer:
When we clone a repo ,the repo is locally called a origin,git automatically sets it,if u want to keep track of the original repo we add an upstream remote so that we can pull latest changes from the repo

2. You have two branches A and B and you have currently made some changes in branch A.
You want to move into branch B but do not want to commit the current changes in branch A.
What will you do?

You answer:

3. You were assigned a work to implement a feature and create a PR to your organization's remote repository.
For this you made a branch (say A) and made some changes and commited them. Now you moved to some other branch 
(say B) to do some other assigned work. But later you realisd that have to complete the task assigned earlier 
first and commited some changes in branch B which are meant for branch A. How will you use git to bring the 
changes from branch B to branch A?

You answer:

3. What is the difference between fetching changes and pulling changes?

Your answer:
git fetch gives you changes from the remote but doesent modify your local working branch
git pull is used to also integrate those changes into your current branch

4. What does -i flag stand for? What is it's significance in git?

You answer:
the -i stands for interactive .it allows you to choose files to stage.it helps in making your work precise.

5. You are working in an organization that follows very strict guidelines for PRs and commits.
You made three commits in your PR and the maintainer says you were supposed to make a single commit.
What will you do in this case?

You answer:


6. Explain `git merge` and `git rebase` with example(s).

You answer:git merge preserves history ,a merge commit is formed. git rebase oves your branch's commit on top of another branch giving a linear history

7. Write the flow how you create a repository and push changes to it. Also mention the commands used at each step.

You answer:
mkdir project
cd project(path to project)
git init
git remote add origin (url)
do some changes or add a readme
use git add . to add all files or git add (filename) for specific file
git commit -m "(commit message)"
git push 


8. How would you prevent a file or folder from getting tracked by git?

Your answer:
create a .gitignore file , all the file names written in this will be ignored by git

9. You did not implement the step you mentioned in question 8 and now you have committed and pushed your database's
secret key to the github. How will you remove the key from your git's commit history to avoid any misuse?

You answer:

---
