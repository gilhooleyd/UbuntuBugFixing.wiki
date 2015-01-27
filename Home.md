## Important Links
[Most recent bitsized bugs](https://bugs.launchpad.net/ubuntu/+bugs?field.searchtext=&field.status:list=TRIAGED&assignee_option=none&field.assignee=&field.bug_reporter=&field.bug_commenter=&field.subscriber=&field.structural_subscriber=&field.component-empty-marker=1&field.tag=bitesize&field.tags_combinator=ANY&field.status_upstream-empty-marker=1&field.has_cve.used=&field.omit_dupes.used=&field.omit_dupes=on&field.affects_me.used=&field.has_no_package.used=&field.has_patch.used=&field.has_branches.used=&field.has_branches=on&field.has_no_branches.used=&field.has_no_branches=on&field.has_blueprints.used=&field.has_blueprints=on&field.has_no_blueprints.used=&field.has_no_blueprints=on&search=Search&orderby=-date_last_updated&start=0)  
[Tutorial](http://packaging.ubuntu.com/html/index.html)  
[Setup](http://packaging.ubuntu.com/html/getting-set-up.html)

## Dev communication
### IRC channels
#### Freenode
\#ubuntu-quality -- the new and improved bug fixers  
\#ubuntu-bugs -- older but still popular bug fixers  
\#ubuntu -- general help  
\#ubuntu-devel  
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
Testdrive is usefull for when you need a full virtualized environment for testing.[here](https://wiki.ubuntu.com/QATeam/Testdrive Installation guide is here)

## Package Types
When linux was first created packagers did not use specific version control. Instead, they created layered tarballs with each official version and implemented changes from different developers in the form of "patches". Many packages are still maintained in this way, so it is necessary to know how to use both the apt-get system of obtaining source code as well as using bazaar (Ubuntu's version control).

### Traditional packaging
#### Example Code
* Get package (not recommended)-- 'apt-get source <package_name>'
* Get package from dev release (recommended) -- 'pull-lp-source <package_name>'
* Get package for specific release -- 'pull-lp-source <package_name> <version>'
#### Deb Diffs
* This is what one should submit as a bug fix to a traditional package
* Build package first -- 'debuild -S'
* Structure -- 'debdiff <package_name>_1.0-1.dsc <package_name>_1.0-1ubuntu1.dsc'
 [More information can be found here](http://packaging.ubuntu.com/html/traditional-packaging.html)

### Ubuntu Distributed Development (UDD)
 [More information can be found here](http://packaging.ubuntu.com/html/udd-intro.html) 


# Merge Requests
After you have finished your bug and submitted a fix, it is important to set up the merge request to make it easier for the developers to use your code. The general workflow is to push your code to a branch with the following structure
'lp:~<user-id>/ubuntu/<distroseries>/<package>/<branch-name>'

Next open the bug page (this can be done with 'bzr lp-open') and click the "Propose for merging into another branch"

You may wish to include a debdiff with your merge proposal to make things easier for developers.
