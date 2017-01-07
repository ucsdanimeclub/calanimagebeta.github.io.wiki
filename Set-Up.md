# Setting Everything Up

## Introduction to the Club Website
The club website is a simple website written in HTML and CSS using Bootstrap [http://getbootstrap.com/](http://getbootstrap.com/). Bootstrap is a framework that makes it super simple to add cool features to websites, since they already coded the features for you. Bootstrap is already completely set up with the website, though, so there's no need to worry about that for now!

Finally, Github has their own software to manage Github repos, but I always use command line git, so this guide will focus on that.

## Things to Download
1. Git [https://git-scm.com/](https://git-scm.com/)
2. Your code editor of choice.
    You can use any code editor, but my personal favorite for HTML/CSS editing is Sublime Text. You can find them at [https://www.sublimetext.com/](https://www.sublimetext.com/)

## Setting Up A Local Repository/Simple Git Tutorial
Git is a version control system that makes it easy for multiple people to work on the same files at once. Each person creates a version of the "master" repository on their local computers, makes changes to their local version, then merges their changes with the "master" repository. Github is a Git repository hosting service that makes it easy to manage and share Git repositories online (you can also host Git repositories on any server, but then you don't have the nice UI and other features Github provides).

Now, I'll explain how to create that local version that you will edit and then merge with the "master" repository on Github.

1. Log into Github using the Cal Animage Beta account login information found in the sidebar of the Facebook Officer Forum group.

2. From the "Your Repositories" menu on the right side, click on the "calanimagebeta.github.io" repo. This is the repo holding the code for the club website!

3. Click on the green "clone or download" button, and then click on "download zip". This is the easiest way (imo) to get the files and be done with it. You can also use git clone, but downloading is quick and sufficient for our purposes.
![feawf](http://imgur.com/6aRinXj)
![feawf](http://imgur.com/R4u6BXk)

4. Extract the files in the zip into whatever folder you want to work in.

5. **On Windows**: Right click inside the folder with the files that you extracted. If you downloaded Git correctly, you should see an option for "Git Bash Here". Click this. This opens up a command line prompt for Git commands.

    **On Mac**: Open up your terminal. Navigate to the folder containing your files using the `cd <pathname here>` command.

6. Using the command line, type `git init`. This initializes a new local git repository inside the folder.

7. Using the command line, type `git remote add origin https://github.com/calanimagebeta/calanimagebeta.github.io.git`. This sets up Github as our remote repository, meaning that we can now send your changes into the Github repo so everyone else can see your changes as well, as well as getting other people's changes too.

8. Congrats! You should now be all set up with Github!
