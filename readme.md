### cd
Change the current directory
Usage: cd /home/user
Example: cd .. goes back one folder


### pwd
Prints the current working directory.
Usage: pwd
Example: /Users/mansisangan


### madir
Creates a new directory.
Usage: mkdir myfolder
Example: mkdir linux-git-cheatsheet

### rm
Remove files or directories.
Usage: rm filename.txt
Flags: -r removes a folder, -f force delete

## cp
Copies files from one place to another.
Usage: cp file1.txt file2.txt
Flags: -r copy a whole folder


### mv
Moves or renames a file.
Usage: mv oldname.txt newname.txt
Example: mv file.txt /home/user/documents

### cat
Displays the contents of a file
Usage: cat readme.md
Example: cat file.txt


### grep
Searches for text inside files.
Usage: grep "hellp" file.txt
Flags: -i ignore case, -r search folders

### chmod
Changes file permissions.
Usage: chmod 755 file.txt
Example: chmod +x script.sh makes it executable

## Git Commands

### git init
Initilizes a new Git repository.
Usage: git init
Creates a hidden .git folder in your directory

### git add
Stages files to be committed.
Usage: git add readme.md
Example: git add . stages all files


### git commit
Saves staged changes to the repository.
Usage: git commit -m "your message here"
Example: git commit -m "Add ls command"

### git branch
Lists, creates, or deletes branches.
Usage: git branch
Example: git branch -d branchname deletes a branch


### git merge
Merges a branch into the current branch.
Usage: git merge branchname
Example: git checkout main then git merge cmd-ls
