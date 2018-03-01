Now that the trivial setup stuff is out of the way, this is where the real stuff starts!

# Index
* [Cloning Repositories](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#cloning-repositories)
  * [Exerclise](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#exercise)
* [Adding Changes](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#adding-changes)
  * [Exercise](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#exercise-2)
* [Making the Commit](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#making-the-commit)
  * [Exercise](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#exercise-3)
* [Synchronizing Changes](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#synchronizing-changes)
  * [Exercise](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#exercise-4)
* [Final Exercise](https://github.com/mannrobo-training/intro-to-git/wiki/Part-5:-Local-Repositories#final-exercise)

# Cloning Repositories

In order to work with code from a repository, you must **clone** the repository to your local machine. By cloning the repository, you are making a copy of the repository on the remote (GitHub) for you to use on your computer.

Cloning a repository is simple -- just use the `git clone REPO_URL` command like this:
```
git clone https://github.com/mannrobo/clawbot-testing
```
That command will clone the _[mannrobo/clawbot-testing](https://github.com/mannrobo/clawbot-testing)_ repository to your computer. 

You can get the link for cloning a repository from the GitHub website like this:

![image](https://user-images.githubusercontent.com/10427974/36822356-a700c094-1cc5-11e8-8f25-2b64ea58f1df.png)

> ## Exercise
> 
> Use what you just learned above to clone your group's intro-to-git repository.

# Working With Files

Now that you've cloned the repository, you can use your favorite editors and tools to modify the repository files. Just edit files as you normally would anything else on your computer. For example, you can use RobotC to open your `.c` files for easy editing. 

> ## Exercise
> 
> Modify the `edit-me.txt` file with the correct answers to the simple math problems.

# Adding Changes

Now that you've modified some files, you'll want to save a new checkpoint in the repository's history that includes your updated files. 

First, let's verify that files were modified. You can see what changes have been made by running `git status`. 

![image](https://user-images.githubusercontent.com/10427974/36822662-38699a82-1cc7-11e8-8abc-f437ed6aaf7c.png)

### Notice that files not yet added/staged appear in RED.

Next, you'll need to add the files that you wish to commit. Adding files will _stage_ them to be committed in their current state. If you make changes after adding a file, you'll have to add it again. 

Add files using `git add FILENAME` like this:
```
git add robotControl.c
```

You can also add all files that are in the current directory by running this command:
```
git add .
```
The `.` in that command represents the current folder.

After adding the files, run `git status` again to see what changed. 

![image](https://user-images.githubusercontent.com/10427974/36822850-3c9ade9e-1cc8-11e8-98f3-9ff43fc57c00.png)

### Notice that the files you added now appear in GREEN.

> ## Exercise
> 
> Add the `edit-me.txt` file that you just edited to the stage.

# Making the Commit

Remember that a **commit** is like a version checkpoint in a repository's history. When you run `git commit`, you create a new checkpoint that includes changes made in the files you staged/added.

If you run `git commit` and don't specify any options, you'll be taken to the text editor to finish up your commit message. Depending on your default text editor, whether it be `vim`, `nano`, `npp`, `code`, or something else, the interface will look different. 

Instead, to avoid the hassle of firing up the text editor, we can use the `-m` option to pass in our commit message instead.

**Commit Messages** are very important to your repository history. They should be 50 characters or less, and include a brief description of what changes you made. When you review the history, you'll see these messages and be able to determine what happened at various checkpoints. 

An example of a good commit message might be...
* `Fixed bug where claw opened too slowly`
* `Updated motor configurations`
* `Deleted code for lift that we removed from robot`
* `Refactored the dri![image](https://user-images.githubusercontent.com/10427974/36822850-3c9ade9e-1cc8-11e8-98f3-9ff43fc57c00.png)
ve code`

Some examples of bad commit messages might be...
* `Updated robot.c`
* `Fixed stuff`
* `Fixed a bug`
* `Added some code`

Additionally, there are some special keywords that you can include in a commit message to perform certain actions on GitHub. We'll discuss this more later when we get into GitHub's extra features.

To perform a commit, run this command:
```
git commit -m "YOUR MESSAGE GOES HERE IN QUOTES"
```
Edit Message

After committing your changes, you can run `git status` again to verify that all changes were committed. If you have no uncommitted changes, the bottom line will read `nothing to commit, working tree clean`.

![image](https://user-images.githubusercontent.com/10427974/36823502-72f8b2a6-1ccb-11e8-9e3c-358f97d87f19.png)

> ## Exercise
> 
> 1. Commit your changes to the `edit-me.txt` file and provide an appropriate message.
> 2. After the commit, run `git status` again to verify that all changes were committed.

# Synchronizing Changes

Now you've made changes to your local repository on your machine. In order to share these changes with collaborators and send them up to GitHub, you must perform a **push**.

Push changes by running this command:
```
git push
```
> ## Exercise
> 
> Go ahead and push the commits you made up to GitHub.

You also can pull down changes from the remote. For example, if a teammate modified a file and pushed their changes, you would want to download those changes to your local repository.

If the remote has newer commits than the local repository, then you will not be allowed to push. To correct this, you will have to pull down the remote changes first.

Pull changes by running this command:
```
git pull
```

Sometimes, when a file is modified on the remote and you pull down the changes, a conflict may arise. Git will alert you of this and mark up the conflicted file using conflict notation like this:

```
<<<<<<< HEAD
9 - 3 = 6

6 - 4 = 2
=======
9 - 2 = 
>>>>>>> 9d189c14171562ebef0f8f9988ccf97fade3e4e1
```

You can view the conflict notation by opening the conflicted file in your editor. This can be quite intimidating at first to deal with. The top part (below the `<<<<<<< HEAD` and above the `=======`) is the version of the file that you have on your machine. The bottom part (below the `=======` and above the `>>>>>>> COMMIT-ID-HERE`) is the version from the remote. The number after the `>>>>>>>` represents the commit ID, which we discussed earlier.

Just decide which part you want to keep, and delete the conflict markers. Then `add`, `commit`, and `push` again like you normally would. 

For example, I decided that I want to keep the top version, so I resolved the conflict by deleting the other one and leaving only this:
```
9 - 3 = 6

6 - 4 = 2
```

For more information on Git conflicts, see the [GitHub documentation on merge conflicts](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/).


***


> # Final Exercise
> 1. Delete the `delete-me.txt` file, then add/commit/push the change.
> 2. Create a new text file of your own with the words "Hello World!" in the repository, then add/commit/push the change.