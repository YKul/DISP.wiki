# Learning Objectives
* Access a terminal on your machine
* Navigate your file system through the command-line
* Use the command line to create some folders and files

# Tasks
## 1. Access a terminal and set up bash
Follow [these instructions](https://carpentries.github.io/workshop-template/install_instructions/) under "The Bash Shell" for your respective system. If you followed all the instructions, you should now have your terminal open and ready to work in the bash shell.

Note that the Windows instructions will also install Git on Windows machines, which we will need later anyways.

##2. Get to know your terminal
Your terminals may look slightly different, but you should see something similar to `[USER_NAME]@[COMPUTER_NAME]:[DIRECTORY_PATH]$` followed by a text cursor (also called a "caret"). It is OK if some information like your username or computer name are not shown.

For example: `user123@lab_computer:~$`
### Filesystems, Directories, and Paths
A directory is just a "folder". Everything on your computer is organized as a hierarchy of folders within folders, and files with data within folders to make a filesystem. The directory path tells you which folders to follow to get to a specific location in the filesystem. The terminal works from a point within your filesystem that we call the "Working Directory". For example, if we want to open a file, we either need to change our "Working Directory" to the folder containing the file before opening it, or if we don't want to change our working directory, we can give a precise path to the file. 

For example: `/home/yourusername/Desktop/my_file.txt` which is equivalent to `~/Desktop/my_file.txt`

In the above example, the `~` is a special file path symbol which represents your HOME directory, which you may be familiar with as your user directory. This may be shown long-form on your terminal (For example`/home/yourusername/` or `C:\Users\yourusername\`. Note on Mac and Linux systems your filepaths start with a `/`. This actually represents your 'root' folder, similar to `C:\`. 

Also note that Windows file paths use the backslash '\' whereas Mac and Linux use the forward slash '/').  The `$` is a "prompt symbol", indicating that the terminal is waiting for a command.

#### Practice
Consider the following example of a MacOS filesystem: 

![](https://www.oreilly.com/api/v2/epubs/9781449328962/files/httpatomoreillycomsourceoreillyimages1448104.png)

<details> 
  <summary>(Click to show answer) Write the full filepath to manual.pdf (filepaths are case-sensitive) </summary>
   /Users/smith/Desktop/manual.pdf`
</details>

https://www.youtube.com/watch?v=id3DGvljhT4