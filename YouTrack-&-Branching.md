This is a guide on how to use YouTrack and work with Git branches during development. Code and steps will be explained and serve as a reminder of what is good practice on the project.

## YouTrack

So you made up your mind and want to start work on your assigned task. For the purposes of this tutorial let's say that your task is "Create event list UI". First thing you want to do is go to Issues and click Create Issue button which opens new issue form.

After that you have to name your issue and write a description. The summary should be clear and concise, while the description can contain things you plan to do in this issue or what is the goal of this issue. For bugs this could contain instructions how to recreate the bug if someone else wants to tackle it.

On the right side you can choose what do you want the issue to be. Scrum state should be OPEN, while other things could be anything. Story points should be written in and signify the effort or difficulty of that particular issue. Priority usually isn't that important but you should put the issue into the correct sprint and choose a type. 
* Task - basic block of the process. Examples are "Creating UI for Login screen" or "Building backend for Registration"
* Bug - small creature. Also, an error in the code which doesn't cause serious issues but should be corrected such as screen not scrolling or weird characters on entry
* Epic - collection of tasks, essentially a group. Example of that would be epics for phases in the project
* Documentation - process of writing or documenting other tasks or parts of the project. Example would be "Writing description of web service"
* Improvement - choose only if you want to improve a certain issue. Do not confuse with bugs.
* QA (Test) - testing and checking already existing issue that you have finished. Also applies to unit testing and example of it would be "Testing login data is correctly sent"

When all this is done, you need to add this issue to the board. Clicking on "Add to board" button you will get a dialog box in which you have to enter where it will show up. Text field Command will offer you boards and sprints to put that issue there. Epics do not require adding to boards. Example of that would be: add Board SportLoc Kanban Board First sprint 

Apply the command and click Create. The issue is now created and you can see check it out in two ways. First is to go to Agile Boards and clicking on "Unresolved issue not visible on board" or clicking on Issues and finding it in the Issue list. The issue is currently OPEN, but should be changed to SHORTLISTED. You can assign yourself or any other member to that issue and view it in Agile Boards under SHORTLISTED column.

## Branching
Before doing anything you should put the assigned issue in IN PROGRESS column. This indicates that you have started your work and have begun learning or coding the project. Open your git bash console in your project folder and type:

`git checkout develop`

This positions you on _develop _branch. From there you can branch out your task branch. In this example it will be _SL-5_, but after SL there can be any number which uniquely identifies your task. Pulling of develop branch on your local repository should be done before creation of a new branch:

`git pull`

Git will now automatically pull changes that have been merged onto develop branch and now you can create your new branch:

`git checkout -b SL-5`

Great. Now you are positioned on your branch and you can create things, change existing things, implement elements and other work related things. After you are done with your work and think it is alright put your changes on Git using these commands:

`git add .`

`git commit`

Command adds all changed and newly created files to the stating area, which is just list of things ready to be pushed up there. Do the commit command only when you are sure you want to put it there. Vim should be opened and then you press SHIFT+A. This allows you to prepare a message. Enter message subject and then press ENTER to type in commit message itself. Be mindful that subject only allows 50 characters, so keep it clear and concise. When you're finished press ESCAPE and then hold SHIFT and press SHIFT+Z twice. Your message and commit should be ready, and you can execute this with:

`git push --set-upstream origin SL-5`

This will create remote branch on remote repository and files you have selected should be pushed into it. It may ask for your password but that is a may. Now you can put your card into READY FOR REVIEW. If all goes well and the code is accepted you can put the card into RESOLVED and go to GitHub Pull Requests. There create a new pull request by following link given in Bash, name it as your issue (example _SL-5 Something has been done_), write description as git message and add reviewer. He will merge your branch with develop branch if everything is alright.

**Important** Don't forget to make pull request from your branch to DEVELOP.

And now it's merged with develop branch assuming there aren't any conflicts. If your code doesn't pass review or you need to do certain changes fix your issues and repeat everything from adding git files to staging area. It is important not to merge with develop before code review passes! You can commit and push any changes in your code fix as many time as you like but don't merge it unless it's approved. This concludes YouTrack tool and Git branching process. 