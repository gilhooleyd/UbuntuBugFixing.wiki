## Important Links
[Most recent bite-sized bugs](https://bugs.launchpad.net/ubuntu/+bugs?field.searchtext=&field.status:list=TRIAGED&assignee_option=none&field.assignee=&field.bug_reporter=&field.bug_commenter=&field.subscriber=&field.structural_subscriber=&field.component-empty-marker=1&field.tag=bitesize&field.tags_combinator=ANY&field.status_upstream-empty-marker=1&field.has_cve.used=&field.omit_dupes.used=&field.omit_dupes=on&field.affects_me.used=&field.has_no_package.used=&field.has_patch.used=&field.has_branches.used=&field.has_branches=on&field.has_no_branches.used=&field.has_no_branches=on&field.has_blueprints.used=&field.has_blueprints=on&field.has_no_blueprints.used=&field.has_no_blueprints=on&search=Search&orderby=-date_last_updated&start=0)

[Setup](http://packaging.ubuntu.com/html/getting-set-up.html)

[Tutorial](http://packaging.ubuntu.com/html/fixing-a-bug.html) (note: they use bazaar for version control, we will use git)

# General Information

## Dev communication
#### IRC channel: Freenode
\#ubuntu-quality -- the new and improved bug fixers  
\#ubuntu-bugs -- older but still popular bug fixers  
\#ubuntu-devel
\#ubuntu -- general help  
\#ubuntu-desktop -- for gnome, unity, etc help  

#### Mailing Lists  
https://lists.ubuntu.com/mailman/listinfo/ubuntu-devel-announce (announce-only, the most important development announcements go here)  
https://lists.ubuntu.com/mailman/listinfo/ubuntu-devel (general Ubuntu development discussion)  
https://lists.ubuntu.com/mailman/listinfo/ubuntu-motu (MOTU Team discussion, get help with packaging)  
## Using different Ubuntu Versions
Even though you may have Ubuntu installed, many of the bugs call for different releases and have different package requirements. In order work on these systems, Ubuntu has released a few tools that allow lightweight virtualization to take place.
### Chroot
Chroot is the lightest way of testing a different release. It will take a shell and change it's environment such that the top level folder is the folder specified. For example, if I have a file "~/trusty" which holds the Ubuntu Trusty filesystem within it, then the command "sudo chroot trusty" will change the root to appear to be located within this file.

The debootstrap command will create a light Ubuntu filesystem in a specified folder.

More information on these commands can be found [here](http://packaging.ubuntu.com/html/chroots.html).

### TestDrive
Testdrive is useful for when you need a full virtualized environment for testing. More information can be found [here.](https://wiki.ubuntu.com/QATeam/Testdrive Installation guide is here)

# Tutorial

## Setup
Before you start contributing to Ubuntu, your system must be properly configured with the right tools. Visit [this link](http://packaging.ubuntu.com/html/getting-set-up.html) and follow everything on the page to get set up with Launchpad and Bazaar.

Since we're using git for version control, we will need some additional setup. To get gbp, a tool for building git repositories into debian packages, open a terminal and run:

        sudo apt-get install git-buildpackage

Afterwards, create or open the file ~/.gitconfig

        nano ~/.gitconfig

And add the following lines:

        [url "git+ssh://USER@git.launchpad.net/"]
            insteadof = lp:

where USER is your launchpad user name. After that, you should be all set up and ready to go!

## Finding a bug

For your first bug, it will probably be easiest to choose one from the list we've provided you.

When searching for bugs on your own, there are a few things you can do to maximize your potential to find good bugs:

* Search [Hundred Papercuts](https://bugs.launchpad.net/hundredpapercuts) and sort by Date, followed by Status. Newer bugs are more likely to have packages that still have the CURRENT status in bazaar. Also, Bugs with the 'Triaged' status have been confirmed and located by a code expert, and are waiting for a fix

* You may also try searching 'bitesize' on [Launchpad](https://bugs.launchpad.net/). The bugs you'll find there are confirmed by developers to be small enough for beginners to handle. 

## Fixing a Bug

### Preparing for Edits

Once you've found a bug, you will need to get the source code for that package. First, create a dedicated folder for the package and move into it:

    cd
    mkdir OS-<package>
    cd OS-<package>

Next, actually get the package source code:

    sudo apt-get source <package>

Now, we will have gbp create a git-based directory for us to work with:

    gbp import-dsc <package.dsc>

This will likely create a directory similar to the one you just downloaded, except without the version number. Be sure to use this directory when you perform your changes! Finally, install the dependencies for the package:

    sudo apt-get build-dep <package>

It is a good idea to build the package now to ensure it doesn't have any fatal errors beforehand (some of the newer packages are too broken to even test!). First, move into the shiny, new git directory:

    cd <package>

Then build it:

    sudo gbp buildpackage -us -uc

Once gbp finishes its thing (it may take a while), move up into the parent directory, and install it:

    cd ..
    sudo dpkg -i <package>.deb

Now you should have the package installed on your machine, and it is ready to run. Here, you typically try to find the bug yourself, to ensure you understand what you are trying to fix.

When you are finished testing the original package, we will need to remake the git repository (gbp adds a lot of files used for building). Return to the parent directory, and delete the old git repo (the rm instruction may require sudo):

    cd ~/OS-<package>
    rm -rf <package>

Then remake it, like before:

    gbp import-dsc <package.dsc>

### Making a Change

If you are able to get the package to build, its time to start fixing the bug! First, change into your git directory and create a separate branch for your changes:

    cd <project>
    git checkout -b <branch_name>

The convention is to have the branch name be the name of the bug you're trying to fix, followed by "-fix". For example "git checkout -b incomplete_wiki-fix".

You should also add the remote you will eventually be pushing your patch to:

    git remote add origin lp:~<launchpad_username>/<package>

After that, you're finally ready to dig into the source code! Find the error, and fix the bug with your power programming skills.

When you believe you are finished, you should re-build the package to ensure the bug is fixed. It will be easiest to copy the directory you are working in and build that, so it doesn't get filled with build files. Change into the parent directory and copy your git directory:

    cd ~/OS-<package>
    cp -r <package> <package>-test

Now, move into the copied directory, commit all the files you've changed, and build the package (note the extra flag for branch name on buildpackage):

    cd <package>-test
    git add -A
    git commit -am "Commit just for building"
    sudo gbp buildpackage -us -uc --git-debian-branch=<branch_name>

When it finishes building, cd into the parent directory, delete your testing directory and re-install the package

    cd ..
    rm -rf <package>-test
    sudo dpkg -i <package>.deb

You can now test to see that your change has fixed the bug. If it has, great! You can move on. If not, you will have to attempt another fix and try again...

### Pushing your changes

When you are certain that the bug is fixed (and no new ones have been introduced!) it is time to commit and push your changes. First, you should update the Changelog. Ensure you are in your git directory and run:

    dch -i

to be brought to the Changelog with a nearly complete template. Fill out the blank space with a description of what you fixed, and exit the file. Next, commit your changes by running:

    debcommit -a

This essentially git commits all your files, but uses your Changelog entry to generate the commit message. Finally, push your code to launchpad by running:

    git push --set-upstream origin <branch_name>

You're almost there! All you have to do now is submit a merge proposal. Open up [Launchpad](https://launchpad.net/) in your browser, sign in, and go to your page (by clicking your user id in the top-right corner). Navigate to the 'Code' tab, then click on 'View git repositories'. Click on the package you were working on, then select the branch you pushed with. Then click the 'Propose for merging' button (Note: it seems to take some time for the 'Propose for Merging' button to appear, so don't despair if it's not there right away).

In the form that appears, you should only fill out the first three boxes. The 'Target Repository' is the package listed under the 'Code' tab for the package and release you worked on. For example, if the package you were working was called "cool_package", and you submitted a fix for Wily (the Ubuntu release), your Target Repository would probably be "lp:ubuntu/wily/cool_package". Target reference path should almost always be 'master'. You should also write a brief description of what you fixed in the corresponding field as well.

With those filled out, hit 'Propose Merge' in delight. You've just submitted your first bug fix!