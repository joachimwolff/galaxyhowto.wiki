Welcome to the galaxyhowto wiki!

In this wiki we collect steps that are needed to get a vanilla galaxy instance running. 

Get galaxy
---
Fork galaxy from: https://github.com/galaxyproject/galaxy and keep it up to date by merging from time to time upstream into your fork. 

* [Configure upstream](https://help.github.com/articles/configuring-a-remote-for-a-fork/) 
* [Merge upstream](https://help.github.com/articles/syncing-a-fork/)

The original owner repository is https://github.com/galaxyproject/galaxy.

If you want to change something in galaxy e.g. to implement a new feature, please use your own branch ([HOWTO](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)) and do NOT use the master branch. 

Galaxy tools
---
To implement new tools for galaxy please fork: https://github.com/bgruening/galaxytools. To test your tool on your local computer there are two ways: 

1. Use it with planemo
2. Use it with a local galaxy instance 

Planemo
---

Planemo can be configured to resolve the dependencies with conda. However, this can cause conflicts with your conda installation. To solve this I propose the following:

0. Delete ```~/.planemo``` if it exists from any previous planemo installation.
1. Install planemo with pip ```pip install planemo```
2. Run planemo conda_init: ```planemo conda_init --conda_prefix /new/path/not/in/conda/env```
3. planemo conda_install: ```planemo conda_install . --conda_prefix /new/path/not/in/conda/env --conda_exec /new/path/not/in/conda/env/bin/conda```
4. Run test: ```planemo test --install_galaxy --conda_prefix /new/path/not/in/conda/env --conda_exec /new/path/not/in/conda/env/bin/conda --conda_dependency_resolution .```
5. To keep all output of your tools: ```planemo test --install_galaxy --no_cleanup --conda_prefix /home/joachim/conda_planemo --conda_exec /home/joachim/conda_planemo/bin/conda --conda_dependency_resolution --job_output_files . .```

Local Galaxy instance
---
Start galaxy with
> sh run.sh

Configuration changes for galaxy
---
Rename
> config/galaxy.ini.sample

to

> config/galaxy.ini

All changes made in config/galaxy.ini are useable after a restart.


Create an admin account
---
Register a user for your galaxy instance: 

1. Start galaxy
2. In your webbrowser go to localhost:8080.
3. Click on 'User' --> 'Register'

Change in 
> config/galaxy.ini

the line 

> \#admin_users = None

to

> admin_users = your@mail.address,another@mail.address

Activate Javascript
---
To activate Javascript content in a result file of a tool change in the file
>config/galaxy.ini

the line

> \#sanitize_all_html = True

to 

> sanitize_all_html = False

Missing locals
---
Galaxy quits the start up with the following error:
> locale.Error: unsupported locale setting

Fix it with

> sudo apt-get install language-pack-en-base language-pack-de-base

Build charts
---
run
> make charts