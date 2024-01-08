# INTRODUCTION
Welcome to the Wiki page for your introduction to the command-line with bash shell, and version control using Git and GitHub!
The goal of this introduction is to set up tools that will be used during your program, and to begin familiarizing yourself with some fundamental skills.

## Motivation
### Command-line with bash shell
A _shell_ is a language used to control the computer through a command-line interface provided by a _terminal_. _Bash_ is one of the more widely used shell languages, so we will use it too. 

While some people find command-line terminals intimidating or uncomfortable to use at first, it will become second-nature with practice. By starting this practice early, you are gaining confidence with a tool that nearly everyone doing computational work needs to learn, but which rarely gets taught to undergraduates outside of computer sciences.

One important advantage to working with the command-line is that repetitive tasks can be performed using a single line of instruction. You may immediately find it particularly useful for organizing and naming files and folders, or creating back-ups. Another key benefit is that command-line instructions can be shared as reproducible steps, or even programmed using _shell-script_ to automate and reproduce more complex tasks, such as data analysis.

### Git and GitHub
_Git_ is a "version control system", which is a tool for tracking and managing changes to files in a project.

_GitHub_ is a web-based service which offers hosting for storing and sharing Git projects.

Together, these tools allow you to document changes to a project over time, back-up your work, and allow recovery of previous versions. Their true strength is for collaboration by allowing you to share and copy projects, merge contributions from multiple people into the same project, and document contributions from different people.

In research, you may want to host a project's data-set with some automation files used to configure programs and automate the data analysis. This way you can collaborate with other researchers while ensuring methodological transparency and reproducibility of results.

As a student, you may find it useful for keeping web-hosted back-ups of your assignment work and class notes. This way you can have copies of your work accessible on any device and synchronized between devices. There may be collaborative opportunities, but GitHub is rarely introduced at the undergraduate level, so you will have to take the initiative to teach others.

# Learning Objectives
## Command-line with bash shell
* Access a terminal on your machine
* Navigate your file system through the command-line
* Use the command line to create some folders and files

## Git and GitHub
* Create a GitHub account
* Create your first repository
* Install Git
* Commit the folders and files you created from the command-line to your repository
* Set up a Wiki for your repository to introduce yourself

# Tasks
## Setup
To begin, you will need to install Git and make sure you can access the Bash shell.

Please follow the [installation instructions](https://carpentries.github.io/workshop-template/install_instructions/) under "Git" and "The Bash Shell" for your respective system (Windows, MacOS, or Linux). These instructions and videos are provided by [The Carpentries](https://carpentries.org/), which is a non-profit organization that develops lesson plans and conducts workshops to teach coding and data science skills. 

You will not need the nano text editor, however The Carpentries offers a range of free lesson materials, videos, and workshops which you may be interested in following on your own time, so you may wish to install the editor anyways.

## Get to know your Bash Shell
Open your terminal in the Bash shell. Your terminals may look slightly different, but you should see something similar to `[USER_NAME]@[COMPUTER_NAME]:[DIRECTORY_PATH]$` followed by a text cursor (also called a "caret"). It is OK if some information like your username or computer name are not shown.

For example: `user123@lab_computer:~$`

In this case `~` is a special file path character which points to your HOME directory, which you may be familiar with as your user directory. This may be shown long-form on your terminal (For example`/home/yourusername/` or `C:\Users\yourusername\`. Note that Windows file paths use the backslash '\' whereas Mac and Linux use the forward slash '/').  The `$` indicates that we are in a bash shell environment. 

The filepath before the `$` is your "Working Directory". As the name suggests, this tells you where in your file system the terminal is 'working' from. 

### Navigating Your Filesystem
**Commands used:**
1. `pwd` Print Working Directory - Prints the current working directory
2. `cd` Change Directory - Changes the working directory
3. `ls` List - List the directory contents 
4. `clr` Clear - Clears the terminal screen

**Terminology**
* _Filesystem_ - Everything on your computer is either a file containing information, or a folder containing files and/or other folders. The organization of these folders within folder and files within folders makes up a system which we call the "filesystem"
* _Directory_ - A directory is a location (a folder) within the filesystem.
* _Filepath_ - A filepath tells us which folders within folders we need to look in to reach a location/directory in the filesystem. 

It might help to open your computer's file navigator to your user directory so you can follow what we're doing in a way that is more familiar to you. If you are unsure how to do this, please Google "How to open user directory on mac" or "How to open user directory on Windows".

***
**Navigate to your home directory, then to your Desktop**
On the command line, type `cd ~` and press the Enter key to make sure that you are working in your home directory. Note that the `~` is called a "tilde", and is usually made by holding shift and pressing the key to the left of the 1 key on your number row.

Now type `pwd` and press the Enter key. This will return an "absolute path" to your current working directory. 

### Creating Directories
**Commands needed:**
1. `mkdir` Make Directory - Creates a new directory (folder) at the working location



The best way to become proficient with this tool is by **using it**. Try using the terminal to create folders for all your classes to help you organize your notes and assignment work. Whenever you need to make or move files, see if you can do it using the command line, instead!

## GitHub

[test](https://github.com/YKul/DISP/wiki/Git-and-GitHub)