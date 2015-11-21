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

Since we're using git for version control, we will need some additional set up. To get gbp, a tool for building git repositories into debian packages, open a terminal and run:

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

## Fixing Bugs with Bazaar

### Preparing for Edits

Once you've found a bug, you will need create a bazaar repository for the source code:

    bzr init-repo <package_name>

Next, you will need to get the source code. The package path may be found by clicking the package in the bug description, then clicking on the top-left. The first link starting with 'lp' is typically the one you want:

    bzr branch <package_path>

Ensure that the branch status is CURRENT. If it is not (status says OUT OF DATE), it is probably best to find a new bug for now. The brave and adventurous may try to download the development source (using the method described in 'Traditional Packaging') above and forge their way through the issue.

Move into the package directory

    cd <package_name>

It is a good idea to build the package now to ensure it doesn't have any fatal errors beforehand (some of the newer packages are too broken to even test!). This will also alert you if you don't have the dependencies required to build the package

    bzr builddeb -- -S -us -uc

### Creating a patch

If you are able to get the package to build, its time to start fixing the bug! First, try to create a patch:

    edit-patch <patch_name>

If the command completes successfully, you are good to go. Make your changes in the package, and press <Ctrl-d> to exit the edit-patch shell when you are finished.

If there is no patch system installed for that package yet, the command will fail. In that case, move back into your root bazaar repository, and get a copy of the branch for comparison:

    bzr branch <package_path> orig-<package_name>

Make your changes in your first directory. When you are finished, run the following command in your root bazaar repository:

    diff -r orig-<package_name> <package_name>  >  <patch_name>.patch

This will create a patch containing the changes you've made to the original package. Finally, go into your first directory and make a _patches_ directory inside the debian directory. Put your patch file inside that patches folder.

### Testing your changes

Rebuild the package

    bzr builddeb -- -S -us -uc

Next, we'll have pbuilder make it into something that can be installed. Fill in release with the Ubuntu release the package is targeted for (typically Vivid).

    pbuilder-dist <release> build ../<package>_<version>.dsc

You can now install the new package to test it. Move into your pbuilder/<release>_result/ directory and run:

    sudo dpkg -i <package>_<version>.deb

The package is now on your system. Use and test the package to ensure everything still works.

### Pushing your changes

When you are certain that the bug is fixed (and no new ones have been introduced!) it is time to commit and push your changes. First, you should update the Changelog. The command: `dch -i` will bring you to the Changelog with a template. Fill out the the rest of the update and save the Changelog

Next, `debcommit` will commit the changes you've made to the package.

Finally, push your commit to launchpad with:

    bzr push lp:~<yourlpid>/ubuntu/<release>/<package>/<branchname>

Propose this push for merging by running `bzr lp-propose` and clicking the 'Propose for merging link' in the page it brings you to. 
You may wish to include a debdiff with your merge proposal to make things easier for developers.

Congratulations, you've submitted your first bug fix!