# Git / Github crash course 

To work with Git and Github you will need to work using the **terminal** (recommended for people who want to learn the command line) or a **software** like Sourcetree, Gitkraken (osx), etc (google it) . 

For windows users you will not use bash terminal for git , you will use the git terminal, git will make a shortcut for you.

I will pass this crash course using the terminal, for working with other software you will need to read the appropriate **software documentation** . 

After reading my crash course which i will update constantly , please i highly recommend reading the Attlasian - Git Beginner to Advanced course 

https://www.atlassian.com/git/ 

*** 

## Here is a workflow for git so you can understand branching 

![git branch workflow](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/05.svg)

***

## Cloning the project

- got to the folder were you want to clone the project 

`cd /work/myProjectName`

- create a new folder ( or if you have already created a folder skip this step )

`mkdir myProjectName`

- enter the new folder 

`cd myProjectName`

- clone teh project in the folder 

`git clone` **githuburl**

## Branches and the Master branch 

After you have cloned the project you will notice if you run `git branch` that you are on the master branch of the project. You will want to start working on your own branch to add changes to teh project or work on you issue .
- lets make a new branch 

1. First let's check to be sure we are on the master branch 

`git branch`

2. Let's pull the master so we are sure we have the latest changes on the master

`git pull origin master` 

3. Create your personal branch and start work on it (please use the name of your branch, i am using an example name) 

`git checkout -b my-personal-branch`

4. Paranoia check , check to see if you are actually on your local branch 

`git branch`

5. Bingobango you have your branch ready , start work .

## Commiting changes and pushing 

At this point you have finished you work and i guess you want to add your files to git so you are sure you don'y lose your changes. 

1. First let's check the status of your files  

`git status`

2. Then add the files to git so they are prepared for committing 

`git add .` or `git add --all`  

3. After you add your files we need to commit them so they are ready for the push. You will add a commit message to tell people what changes were made on your branch 

`git commit -m "My commit message is composed of these changes" ` 

4. After the commit we are ready to push the changes. From my point of view this is the safest way to do it 

`git push origin my-personal-branch:my-personal-branch` 

5. Work some more and repeat. 


## Finished working let's merge and fix conflicts 

1. Say you finished working and you are ready to create a Pull Request, you need to go to the master branch first ( be sure you have added all your changes and pushed your local branch ) 

`git checkout master `

2. Pull the latest changes to the local branch 

`git pull origin master`


3. Got to your local branch 

`git checkout my-personal-branch`

4. Merge master branch in your personal branch

`git merge master`

5. At this point you will hit some conflicts, we will fix them together

**Learn to work with Git to this point and the rest we will do together**    

6. If you have no conflicts with the master then you are ready for a pull request, still we will do this together

