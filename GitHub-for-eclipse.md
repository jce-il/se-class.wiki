As always, a better tutorial can be found [here](http://www.vogella.com/articles/EclipseGit/article.html).

In general, master is your main branch, HEAD is your local version.

## Installing the plugin
install the plugin from http://download.eclipse.org/egit/updates  (in eclipse).

## Configuring the plugin
In eclipse, go to Windows->Preferences->Team->Git->Configuration
Make sure that your name and email appears under User.

## Upload
Right click your project->Team->Share project
Create a local repository for your project.
Next go to Team->Commit and commit the changes
And lastly,Team->merge
Insert a link to your repository (if its not working, use the **https** (note the s) protocol.
pick source as Head, destination as master, and add Spec


## Download
File->Import->Git->URI
pick the right repository, insert your user name and password, and download the files.


## General working methodology
You should, as a team, establish some ground rules. For example:
* No one commits a code that doesn't compile \ run (bugs are OK, as long as they are documented)
* Before starting to work, you always pull the entire project.
* No one force pushes files, before uploading, you pull or merge and only then you commit and push the project.
Or
* Each one works on a different branch, only one team member is allowed to merge branches to the master.


 
