As always, a better tutorial can be found [here](http://www.vogella.com/articles/EclipseGit/article.html).

In general, master is (a link to) your main branch and HEAD is (a link to) the commit you're working on top of.

## Installing the plugin
install the plugin from http://download.eclipse.org/egit/updates  (in eclipse).

## Configuring the plugin
In eclipse, go to Windows->Preferences->Team->Git->Configuration
Make sure that your name and email appears under User.

## Upload
* Right click your project->Team->Share project. Create a local repository for your project.
* Go to Team->Remote->Fetch from. fill in your github repository information (if you have problems with the address, insert it in https format). This will take a few minutes...
* Next go to Team->Commit and commit the changes. This will also take a few minutes.


## Download
File->Import->Git->URI
pick the right repository (the uri should start with https:/.. and end with .git), insert your user name and password, and download the files.  This will take a few minutes...


## General working methodology
You should, as a team, establish some ground rules. For example:
* No one commits a code that doesn't compile \ run (bugs are OK, as long as they are documented)
* Before starting to work, you always pull the entire project.
* No one force pushes files, before uploading, you pull or merge and only then you commit and push the project.
Or
* Each one works on a different branch, only one team member is allowed to merge branches to the master (usually this one is called the integrator).


* Remarks: there are more advanced possible [workflows](https://www.atlassian.com/git/workflows), e.g. [gitflow](http://nvie.com/posts/a-successful-git-branching-model/)