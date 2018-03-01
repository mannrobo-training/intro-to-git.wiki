Now that the trivial setup stuff is out of the way, this is where the real stuff starts!

# Cloning Repositories

In order to work with code from a repository, you must **clone** the repository to your local machine. By cloning the repository, you are making a copy of the repository on the remote (GitHub) for you to use on your computer.

Cloning a repository is simple -- just use the `git clone REPO_URL` command like this:
```
git clone https://github.com/mannrobo/clawbot-testing
```
That command will clone the _[mannrobo/clawbot-testing](https://github.com/mannrobo/clawbot-testing)_ repository to your computer. 

You can get the link for cloning a repository from the GitHub website like this:

![image](https://user-images.githubusercontent.com/10427974/36822356-a700c094-1cc5-11e8-8f25-2b64ea58f1df.png)

> **Exercise**:
> 
> Use what you just learned above to clone your group's intro-to-git repository.

# Working With Files

Now that you've cloned the repository, you can use your favorite editors and tools to modify the repository files. Just edit files as you normally would anything else on your computer. For example, you can use RobotC to open your `.c` files for easy editing. 

> **Exercise**:
> 
> Modify the edit-me.txt file with the correct answers to the simple math problems.

# Committing Changes

Now that you've modified some files, you'll want to save a new checkpoint in the repository's history that includes your updated files. 

First, let's verify that files were modified. You can see what changes have been made by running `git status`. 

![image](https://user-images.githubusercontent.com/10427974/36822662-38699a82-1cc7-11e8-8abc-f437ed6aaf7c.png)

Next, you'll need to add the files that you wish to commit. Adding files will _stage_ them to be committed in their current state. If you make changes after adding a file, you'll have to add it again. 

Add files using `git add FILENAME` like this:
```
git add robotControl.c
```

> **Exercise**
> 
> Add the `edit-me.txt` file that you just edited to the stage.

