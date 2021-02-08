# Git: Open Source Version Control Software

Git offers a way to quickly edit and sync code from multiple programmers working at the same time. I recommend reading a quick article from the [Free Code Camp](https://www.freecodecamp.org/news/learn-the-basics-of-git-in-under-10-minutes-da548267cc91/) to get a basic understanding. You don't need to do the activities in the article as we will be turning this project into a repository here.

## GitHub
GitHub is currently the number one place to store and collaborate on git repositories. It is used by The Apache Software Foundation, Google, Microsoft, NSA, and tons of other organizations. It's also a great place to store code for a portfolio and contribute to other open source organizations.

If you do not already have an account, [make](https://github.com/) one.

## Git up and running
Wow. That was horrible pun. Let's ignore that.

You probably already have this installed if you are on Linux. If not, the package is probably just ``git`` in every package manager out there.

Here is a good tutorial if you are on Windows:
[How to Download & Install Git on Windows 10
](https://grokshop.tv/how-to-download-install-git-on-windows-10/)

## Uploading the project to GitHub
First, we need to create a repository. Login to Github and press the ``+`` in the top right hand corner. And select ``New repository``

Create a new repo under your account and make sure the boxes for ``readme.md``, ``.gitignore`` or anything else are left unchecked. We are going to push our code here and it would be nice to avoid conflicts.

![github_new_repo](https://user-images.githubusercontent.com/14351490/107168291-6f589380-6978-11eb-9fb0-71f90025eb08.png)

## Preparing to push to GitHub
In the terminal, navigate to to the ``df-hello`` folder. This is the root of our project.

It's a good practice to include a ``readme.md`` and ``.gitignore`` to a git repository.

The readme is just there to tell people what the project is and other applicable details. We are just going to create a simple one.

readme.md:
```
# df-hello
A tutorial on how to create a Django Flutter hello world stack

```
This is a markdown file and can be created like a text file. Just change the file extention to ``.md`` so it is recodnised and renderd correctly.

.gitignore
```
# Byte-compiled
__pycache__/

# Environments
venv/

# Django stuff:
*.log
local_settings.py
db.sqlite3
db.sqlite3-journal
```
A ``.gitignore`` is a file that tells git to ignore files and folders. We included ``__pycache__`` and ``venv`` because these are files specific to our computer. You can find more about that [here](https://www.freecodecamp.org/news/gitignore-what-is-it-and-how-to-add-to-repo/)

## Pushing the Django code
Now we can make this a git repository. (If you ware on windows, you should be able to right click and open a git terminal)
```
$ git init
```

This just created a local repository. Now we need to add all of the files and folders we created. The ``.`` is everything that is not in the ``.gitignore``
```
$ git add .
```

Commit changes with a message. Commit messages are important as they tell what has been built/changes. ``-m`` tells git that the string following it is a message.
```
$ git commit -m "Initial commit. Django completed"
```

Now we need to tell git where our GitHub repository is. (Replace LT277 with your GitHub username)
```
$ git remote add origin git@github.com:LT277/df-hello.git
```

Now, we can finally push our code. (You will have to login if you do not have ssh keys setup)
```
$ git push origin main
```

And now you can see your files on github.com! Git may be daunting at first but it is a very powerful tool for software development. You can read some of the [documentation](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) here if you are interested in how we will likely use it.

Now we can finally get started on the front end! Let's go learn Flutter!