##  Getting started with Git and Github

[Git for beginners on StackExchange](https://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide)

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
git add .gitattributes
git commit -m "LFS track pdf, png, dta, csv files"
git push
~~~
- Note that not all users need to do this; it only needs to be done once per repository.
- If a project anticipates other large/binary file types to be kept under version control, those file types should be added to the list tracked by LFS as above.