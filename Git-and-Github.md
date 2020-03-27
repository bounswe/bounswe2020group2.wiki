<img src="https://www.creatureoftech.com/static/354bd16aecd077e7f0b4cf3948976ce8/ba299/post-git-logo-1200x630.png" height="225"/>

# What is Git?

Git is a free and open source distributed **version control system**. Git’s
purpose is to keep track of projects and files **as they change over time** with
manipulations happening from different users. Git stores information about
the project’s progress on a repository.

A repository has commits to the
project or a set of references to the commits called heads. All this
information is stored in the same folder as the project in a sub-folder
called .git and will mostly be hidden by default in most systems.

So basically. Git keeps track of the changes a couple of people make on a
single project and then merges the code where people have worked on different
parts into one project. This way, when someone introduces a bug, you can
track down the code that introduced the bug by going through the commits.

Commits must be made to a project to tell git that you’re satisfied with the changes you’ve made and want to commit the changes into the main branch called `master` by default.

You can then upload the code to GitHub or BitBucket where authorised users
can either view, pull the code or push changes.

***

<img src="https://i0.wp.com/www.globalemancipation.ngo/wp-content/uploads/2017/09/github-logo.png" height="225"/>

# What is Github?

In essence, GitHub is a service that allows you to host your Git repositories online and collaborate with others on them. You can use GitHub through their web portal as well as the GitHub desktop GUI and the Git Shell.

As a service, GitHub is now used by **12 million developers** and organizations, and has become a fairly popular standard for collaborating on projects and open-sourcing code.

With GitHub, you have the same local process of adding and committing files to an initialized Git repository on your computer. However, you can utilize GitHub to push your changes to GitHub’s hosting service. This allows other people to similarly work on the same project, pull your changes to their computers, and push their own changes to GitHub.

## Download git
You can easily install git on your preferred operating system by following the instructions on this [page](
https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

## Basic Commands
To check your git **version**:

`git --version`

To **create** a local git repository, simply open the folder you want to be a repository and run:

``git init``

To **add a file** to your repository you first need to stage it with the following command:

`git add filename.txt`

After you staged your files, you need to **commit**. Preferably add a message explaining this commit, so that other people know what has been added or changed.

`git commit -m 'your message'`

To see the **status** of your repository you can use the following command. For example, if you added a new file, but not yet committed the changes; this command will show you that there are files to be added.

`git status`

To see the information about **past commits**, you can use the following command:

`git log`

To **push commits** from local branch to remote repository:

`git push`

To **update local repository** with the changes from remote repository:

`git pull`

To **view changes** in local repository:

`git diff`

To **search for a pattern** and print lines matching it:

`git grep 'something'`

To **view local branches**:

`git branch`




