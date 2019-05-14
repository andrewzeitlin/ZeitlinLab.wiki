##  Getting started with Git and Github

- [Git for beginners on StackExchange](https://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide)
- [DIME training materials, including git](https://github.com/worldbank/DIME-Resources)
- Gentzkow and Shapiro [book](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf), [RA manual](https://github.com/gslab-econ/ra-manual/wiki/Getting-Started)

## What to keep under version control, and how 

We will version all files (with the exception of anything in a /temp/ folder), but will use git-lfs to version binary files that would otherwise blow up the repository size.

- See [here](https://git-lfs.github.com/) for instructions to install git-lfs on your local machine.
- When initializing the repository, all files of the following types should be set to be tracked using git-lfs:  *.pdf, *.png, *.dta, *.csv. This is accomplished by executing the following steps at the command line, from within the repository:
~~~
git lfs install
git lfs track "*.pdf"
git lfs track "*.png"
git lfs track "*.dta"
git lfs track "*.csv"
git lfs track "*.xls*"
git add .gitattributes
git commit -m "LFS track pdf, png, dta, csv files"
git push
~~~
- Note that not all users need to do this; it only needs to be done once per repository.
- If a project anticipates other large/binary file types to be kept under version control, those file types should be added to the list tracked by LFS as above.

##  Submodules

We are going to use submodules for two primary purposes:  (1) to provide access to code that is general in its purpose, and that may be useful to update, and (2) for overleaf repositories. In the latter case, the primary benefit of keeping these as submodules is to control the relative file path needed to push tables and figures from the analytical repository to the paper repository. 

For an introduction to submodules, see [this helpful blog post](https://github.blog/2016-02-01-working-with-submodules/). 

###  Creating submodules

Submodules will typically be added by a PI.  They can be added (using https) with 
~~~
git submodule add https://github.com/andrewzeitlin/submodule_repo_name   destination_folder
~~~
where `destination_folder` is the name of the folder in which the submodule will reside within the parent repo.

### Issues and commenting when the paper is in a submodule

We will keep all issues/comments/planning in the parent module. Use Overleaf comments to flag issues in the draft.

### Pushing content to submodules