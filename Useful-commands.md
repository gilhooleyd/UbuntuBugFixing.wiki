## General Workflow Tips
* Always use tab completion! This will save you a ton of typing
* Never repeat commands! You can always search through your previous commands with with `Control-r`
* Make bash aliases! For long commands/functions that you find yourself running it is very helpful to have an alias
* Bash will complete `!!` to the last run command. Very useful for when you forgot sudo.  
** Ex: `apt-get update` then `sudo !!` 

## Getting help -- The `man` command
This command is at the top because it will be the most useful all-around command for help. Always use it when you need more information or are looking for the right flag
### Keybindings
The man page will have vim keybindings by default. You can move up/down/left/right with k/j/h/l. The `/` key does forward search and the `?` does backwards search. `n` and `N` goes forward and backward in matches.

## Finding files -- The `find` command
This is one of the most helpful commands to find specific files. By default it will simply print out all of the files in the present directory or any directory that it is given. Ex: `find .` or `find \`
### Search by filename -- the `-name` flag
This flag will search for files with a specific name. Bash wildcards can be used here
* Ex: `find . -name "*.c"` -- This will find all c files in the current directory
### Search by type -- the `-type` flag
This flag allows you to search for just files `-type f` or just directories `-type d`
### Search by when a file was modified -- `-mmin`
Searches for files modified a certain number of minutes in the past
*Ex: find all files modified LESS than 5 minutes ago `find . -mmin -5`
*Ex: find all files modified MORE than 5 minutes ago `find . -mmin +5`

### Running another command -- the `-exec` flag
This flag will run a command on all of the files found. Very useful for deleting/moving files or creating symlinks so you have all relevant files in one place.
* Ex: `find . -name *.c -exec ln -s {} ./cfiles` -- This command will take all c files and create a symlink for them in the 'cfiles' directory (assuming it exists). The `{}` in bash stands for the output of a command. It can also be used in pipe directs.

## Searching within a file -- the `grep` command
Grep will search through any files or directories that you give it for a given regex and return the location of the match.
Ex: Searching through files `grep 'needle' haystack1 haystack2`
Ex: Searching through directories `grep 'needle' -r haystackfolder/`

### Showing only filenames -- the `-l` flag
The -l flag will only output the files where a match was found. Alternatively the -L flag will only output the files where a match was NOT found.

### Show line numbers -- the `-n` flag 
The -n flag shows line numbers from files. Pretty simple.

### Using grep with find
*Find all .c files that contain 'myvar': `find -name *.c . -exec grep -l 'myvar' {}`
*Find all files with 'myvar' edited less than 5 minutes ago: `find -mmin -5 -exec grep -l 'myvar' {}`

 