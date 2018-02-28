<img src="http://www.pvhc.net/img180/psnhnunwpaxyikmrahdf.png" height=100>

# What is a repository?

A repository is a special folder that holds your project, including the code. Every project that you work on should take place inside a different repository. Repositories also keep versioned copies of files so you can see what changed.

For more information, see the [GitHub Glossary](https://help.github.com/articles/github-glossary/).

# How does repository history work?

When working with Git repositories, there is a workflow that you must use to properly version your files. You can think of version history as a time machine of sorts that lets you restore and view your code at saved checkpoints. These checkpoints are called **commits**. Every time you create a commit, a version of any files that you have **added** to the commit are saved at their current state.

Here is an example of what a project's commit history might look like:

![image](https://user-images.githubusercontent.com/10427974/36792054-6d3ca00c-1c67-11e8-866d-f6c58c292648.png)

You'll notice  that every commit has a randomly generated hash as an ID. These will become important later when you perform certain Git operations that deal with history. For example, to restore to the checkpoint labeled `auton60 works!`, I would need to know its ID of `6f5754734d4208b7cdc75e0832b800a81bef1b59`. In some cases, the ID can be shortened to the first few characters like this: `6f57547`.