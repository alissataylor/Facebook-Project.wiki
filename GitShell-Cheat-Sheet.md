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


**Changing the Git Shell & Git Bash start in directory**
 
> If you are using the Git Shell provided by the GitHub for Windows application, Git Shell will navigate to a folder you specify on start up.  This is done by modifying the "Clone Path" field inside of the GitHub for Windows application. <br> <br> 

<img src ='hhttp://s22.postimg.org/js845iwv5/Git_Shell_Modification.jpg'>

![Git Shell](hhttp://s22.postimg.org/js845iwv5/Git_Shell_Modification.jpg)

### Checking the Status of your Files

_git status_
> This command tells you what branch you are on, and what status your files are in.

     Example: git status
              On branch Master
              Your branch is up-to-date with 'origin/Master'
              nothing to commit, working directory clean.

>The above example means that there are no tracked or modified files.

>When using git status you may also see 'untracked files' These are files that you have made changes to, but have not committed.

     Example: git status
              on branch Master
              Untracked files:
              Readme 

### Tracking/Staging Files

_git add "file"_

>This command allows you to add your modified files to git's staging area (the holding area for files that are ready to be committed).

    Example: git add README

             git status
             on branch Master
             Changes to be committed:
             new file: README

>If you want to reverse the process you just did (unstage a file) then use the command _git reset HEAD "file"_. You can also modify files that have already been staged, when running a _git status_ they will show up as modified. After the file is modified, you will need to re add it to staging using _git add "file"_.



### Committing
