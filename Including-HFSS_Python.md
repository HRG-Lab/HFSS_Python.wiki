# Submodules
Git uses the [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) feature to allow you to include git repositories as libraries in other projects. This wiki page will be an overview of information on the [Git Submodules tutorial](https://git-scm.com/book/en/v2/Git-Tools-Submodules) while modifying commands so that they are specific to HFSS python. 

## Adding a Submodule 
To include HFSS_Python as a submodule in another repository, use the following command 

```bash
$ git submodule add https://github.com/HRG-Lab/HFSS_Python.git
```
After this operation is completed, running `git status` in the root of the repository should show the following
```bash
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   .gitmodules
        new file:   HFSS_Python
```
The *HFSS_Python* repository has been added to the new repository in its own directory, and a *.gitmodules* file has also been added. 