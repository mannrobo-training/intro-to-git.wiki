# What is a terminal?

The terminal is a text-based interface for input and output from a computer system. In simpler terms, it's a prompt where you can enter commands for the computer to run and view the output. 

Git for Windows comes with its own terminal that you can use, which emulates a Linux terminal. Open the terminal by locating the `Git Bash` icon on your desktop or in the start menu.

![image](https://user-images.githubusercontent.com/10427974/36766943-1b22fcc8-1c06-11e8-9183-19fef730f722.png)

# What commands are there?

Here are some of the basic commands we'll be using:
* `ls` - Lists all files in the current directory.
* `cd` - Changes the current directory.
* `history` - Displays a list of commands you've run before.
* `clear` - Clears the terminal.
* `git` - The command for Git operations! We'll learn more about this later.
* `mkdir NAME` - Makes a new folder in the current directory entitled `NAME`
* `cp SOURCE DESTINATION` - Copies a file called `SOURCE` to the folder `DESTINATION`
* `mv SOURCE DESTINATION` - Moves a file called `SOURCE` to the folder `DESTINATION`.
  * Can also be used to rename files like this: `mv robotfile.c robotmagic.c` renames `robotfile.c` to `robotmagic.c`.
* `exit` - Closes the terminal and ends the session.

# Working with directories

One of the most important things to understand about using the terminal is the concept of the file system. You use the file system all the time - It's where your downloaded files and other files on your computer reside.

By default, when you start the terminal, you'll always end up at your **home directory**. The home directory is represented by the symbol `~`. You can return to your home directory at any time by simply running the command `cd`. You can change to any other folder by typing `cd FOLDERNAME`, as shown in the example below. You can list files and folders that exist inside a directory by running the command `ls`.

![image](https://user-images.githubusercontent.com/10427974/36767178-5d9869f2-1c07-11e8-90e2-3a7f3d5e340e.png)
