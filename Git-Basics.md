# Version Control

Version control is a system that records changes to a file or set files over time so that you can recall specific versions later. There are mainly three kinds of version control systems:
* Local version control systems(LVCS)
* Centralized version control systems(CVCS)
* Distributed version control systems(DVCS)

Briefly defining, LCVS basically copies the files into another directory. CVCS has a single server that contains all versioned files to make it easy to collaborate. DVCS also has a server that contains all the files of versioned files but every client is also a mirror of the repository, so that in case of an unexpected situation on the server, all the files from a client can be copied back to the server. Git is a DCVS.

# Git

##Installing Git
###Installing on Linux

If you are on a Debian-based distribution like Ubuntu:

    $ sudo apt-get install git-all

If you are on a RedHat-based distribution like Fedora:

    $ sudo dnf install git-all

###Installing on Mac

You can download the binary installer file from [here](http://git-scm.com/download/mac)

###Installing on Windows

You can download the binary installer file from [here](http://git-scm.com/download/win)

##Configuring Git

The first thing you should do when you install Git is to set your user name and email address. This is a must because Git uses your identity when committing.

    $ git config --global user.name "Your Name"
    $ git config --global user.email your@email.com

##Using Git

You can easliy create a new git repository in an existing directory by just typing

    $ git init

This will create an empty repository and if you want to add your existing file to repository you can simply write

    $ git add *
    $ git commit -m "Initial Commit"

Since we will be using Github throughout our project there is no need to create a new repository in your computer. you can easily clone an existing repository by writing

    $ git clone [url]

In our project you can get the files by writing 

    $ git clone https://github.com/bounswe/bounswe2016group10.git

###The Three States

The main thing about Git to know for a user is the three states of the files on the repositories:
* Committed: The data is safely restored in your local database.
* Modified: The data has been changed but not have been committed to database yet.
* Staged: The file that has been marked as modified in order to go into next commit snapshot.

###Checking the status

The main tool you use to determine which files are in which state is `git status` command.
If you have an up-to-fate repository, when you use the command `git status` it will say

    $ git status
    On branch master
    nothing to commit, working directory clean

###Tracking New Files

When you add a new file to the working directory, when you use command `git status`

    $ git status
    On branch master
    Untracked files:
        (use "git add <file>" to include in what will be committed)

          NewFile.txt

    nothing added to commit but untracked files present (use "git add" to track)

As the command line prompts, you can easily track the new file via

    $ git add NewFile.txt

When you make this change and use the `git status` command again,

    $ git status
    On branch master
    Changes to be committed:
        (use "git reset HEAD <file>..." to unstage)

          new file: NewFile.txt


After these steps the new file will be staged.

###Staging modified files

When you make changes to a previously tracked file, you need to use `git add` command to make it staged again. For example, If you change the README.md file from the repository and use command `git status`

    $ git status
    On branch master
    Changes not staged for commit:
        (use "git add <file>..." to update what will be committed)
        (use "git checkout -- <file>..." to discard changes in working directory)
 
          modified: README.md

After using `git add README.md`, 

    $ git status
    On branch master
    Changes to be committed:
        (use "git reset HEAD <file>..." to unstage)
 
          modified: README.md

###Ignoring files

Git always prompts newly added or modified files when you ask it the status of files, but there will always be files that are not wanted to be added to repository (like binary files). For that purpose, git includes a `.gitignore` file in your working directory to ignore some files. There are rules for the patters in `.gitignore` file:
* Blank lines or lines starting with `#` are ignored.
* Standard glob patterns work. (`*` `?` `[...]`)
* You can start patterns with a forward slash (`/`) to avoid recursivity.
* You can end patterns with a forward slash (`/`) to specify a directory.
* You can negate a pattern by starting it with an exclamation point (`!`)

An example `.gitignore` file:

    # no .o files
    *.o

    # but track a.o, even though ignoring .o files in the above rule
    !a.o

    # only ignore the a.txt file in the CURRENT directory, not in subdirectories
    /a.txt

    # ignore files in the temp/ directory
    temp/

###Viewing changes

When I add a new line to a file and want to see what I modified, I can use `git diff` command

    $ cat README
    Hello
    $ echo "World" >> README
    $git diff 
    diff --git a/README b/README
    index 41979c4..3f8aa0f 100644
    --a/README
    ++b/README
    @@ -1 +1,2 @@
     Hello
    +World 

If you want to see what differences are staged and will be committed. You can use `git diff --staged`. This will not show the current differences between files. Instead, It will show the difference betwwen the file in the repository and the file that is staged to be committed.

##Committing changes

You can simply use `git commit` command to commit the staged changes in the directory but it will propmt you to add a commit message, that's why use `git commit -m "message for commit" `

If you want to skip the `git add <file>` step and directly commit the all tracked file you can simply use `git commit -a -m "Message for commit"`

If you delete a file from the repository. You can commit this change by simply using `git rm <file>` command

#Viewing the commit history

You can simply use `git log` command to view commit history. If you want further detail about commit history, you can check [this link](https://git-scm.com/docs/git-log).

#Undoing things

When you do a commit but forget to add some changes, there is no need to make another commit, you can add changes to your last commit by `git commit --amend` command

    $ git commit -m "Bug#123123 Solved"
    $ git add README
    $ git commit --amend

If you make a file staged but want to make it unstaged, you can use `git reset HEAD <file>` command.

If you modify a file but want to unmodify it, you can use `git checkout -- <file>`.

##References

* <https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control>
* <https://www.atlassian.com/git/tutorials/setting-up-a-repository/>
* <http://www.vogella.com/tutorials/Git/article.html>