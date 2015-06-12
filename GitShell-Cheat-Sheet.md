### Directory Setup

**cd**

_cd_
> When opening gitshell and starting your project, you need to tell Git Shell where your files are, the command cd (change directory) does this.

    Example:  C:\Users\user.name\git\MyCoolProject123

_cd .._
> This backs you up in your file path so that you can tell cmd line where your git files are > C:\Users\YourName)

_cd git_ 
> This chooses the next part of your file path > C:\Users\YourName\Git)

_cd .\_
> (hit the tab button here) you can then keep pressing the tab button to finish off your path, it will cycle through what is in that location, you can then pick your final portion of the path > C:\Users\YourName\Git\Facebook-Project


_Changing the Git Shell "start in" directory_
> If you are using the Git Shell provided by the GitHub for Windows application, Git Shell will navigate to a folder you specify on start up.  This is done by modifying the "Clone Path" field inside of the GitHub for Windows options menu. 


### Checking the Status of your Files

_git status_
> This command tells you what branch you are on, and what status your files are in.

     Example: git status
              On branch Master
              Your branch is up-to-date with 'origin/Master'
              nothing to commit, working directory clean.

>The above example means that there are no tracked or modified files.

>When using git status you may also see 'Untracked files'. These are new files that have been newly added too the Git project.

     Example: git status
              on branch Master
              Untracked files:
              Readme 

>You may also see 'Changes not staged for commit' or 'Changed but no updated'. These are files that you have made changes to, but have not added to the tracking/staging area.

>Lastly, you may see 'Changes to be committed'. These are files that you have made changes to, and have added to the tracking/staging area.


### Tracking/Staging Files

_git add "file"_

>This command allows you to add your modified files to git's staging area (the holding area for files that are ready to be committed).

    Example: git add README

             git status
             on branch Master
             Changes to be committed:
             new file: README

_git add ._ or _git add -A_ or _git add --all_  

>When working with multiple files, you can add them all to the staging area at one time using the -A or --all options. 

_git reset HEAD "file"_
>If you want to reverse the process you just did (unstage a file) then use the command above. You can also modify files that have already been staged, when running a _git status_ they will show up as modified. After the file is modified, you will need to re add it to staging using _git add "file"_.



### Committing

>Once a file or file(s) have been added to the staging location, they are ready to be committed so Git can track the changes. 

     Example: git commit 
              