##  Getting started 

To get started, all users should do three things:

1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Install [git-lfs](https://git-lfs.github.com)
3. (Optionally) install the [Github desktop client](https://desktop.github.com/).

The first of these is the backbone of working with git, and allows the most flexible set of operations. The second handles larger files without blowing up repository sizes and slowing transfer speeds any more than necessary. And the third is a user-friendly interface for the basic git operations, which eases the learning curve considerably.

##  Resources for learning about git, github, and related practices

- [Atlassian git tutorial materials](https://www.atlassian.com/git)
- [Git for beginners on StackExchange](https://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide)
- [DIME training materials, including git](https://github.com/worldbank/DIME-Resources)
- Gentzkow and Shapiro [book](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf), [RA manual](https://github.com/gslab-econ/ra-manual/wiki/Getting-Started)
- [A nice slide deck](https://raw.githack.com/uo-ec607/lectures/master/02-git/02-Git.html#66) from Grant McDermott (with emphasis on R but plenty about the command line)

## What to keep under version control, and how 

We will version all files (with the exception of anything in a /temp/ folder), but will use git-lfs to version binary files that would otherwise blow up the repository size.

This means we will version both **data** and **code**.

### Git LFS : installation and repo set up

- See [here](https://git-lfs.github.com/) for instructions to install git-lfs on your local machine.
- When initializing the repository, all files of the following types should be set to be tracked using git-lfs:  *.pdf, *.png, *.dta, *.csv. This is accomplished by executing the following steps at the command line, from within the repository:
```
git lfs install
git lfs track "*.pdf" "*.png" "*.dta" "*.csv" "*.xls*"
git add .gitattributes
git commit -m "LFS track pdf, png, dta, csv files"
git push
```
- Note that not all users need to do this; it only needs to be done once per repository.
- If a project anticipates other large/binary file types to be kept under version control, those file types should be added to the list tracked by LFS as above.

### Git LFS : troubleshooting

When you are cloning a repo for which LFS has already been set up, you will need to initialize LFS for that local repo. Github Desktop automatically prompts you to do so when you are cloning the repo, and is recommended for cloning such repos. If you are running into any LFS related issue (including .dta files not being recognized by Stata, for example), you can always run `git lfs install` on GitBash to ensure LFS has properly been initialized (it cannot hurt to run this even if it has indeed been initialized before). Other commands that may come in handy are `git lfs update` in case of some errors (which GitBash would tell you to run), and `git lfs ls-files` to list the files currently tracked under LFS as a way to check the set up.

More helpful troubleshooting steps are outlined in [this slack message](https://gui2de.slack.com/archives/CV8EK6A8Y/p1706809600804549).

##  Submodules

We are going to use submodules for two primary purposes:  (1) to provide access to code that is general in its purpose, and that may be useful to update, and (2) for overleaf repositories. In the latter case, the primary benefit of keeping these as submodules is to control the relative file path needed to push tables and figures from the analytical repository to the paper repository. 

For an introduction to submodules, see [this helpful blog post](https://github.blog/2016-02-01-working-with-submodules/). 

###  Creating submodules

Submodules will typically be added by a PI.  They can be added (using https) with 
```
git submodule add https://github.com/andrewzeitlin/submodule_repo_name   destination_folder
```
where `destination_folder` is the name of the folder in which the submodule will reside within the parent repo.

### Issues and commenting when the paper is in a submodule

We will keep all issues/comments/planning in the parent module. Use Overleaf comments to flag issues in the draft.

### Pulling updates from submodules

Updating a submodule when it has been updated on the remote repository can be done in one of two ways.

One option is to (1) change directories to inside the submodule, and pull changes; followed by (2) changing directories to the parent repository, stage and push changes there.

Alternatively, this can be done in one step from the parent repository with the command 
```
git submodule update --remote --merge
```

It can be helpful to create an 'alias' for this that makes the syntax easier. Within a repository, 
```
git config alias.supdate 'submodule update --remote --merge'
```
or add the `--global` option and do this only once per machine.  Then `git spull` does the work of updating submodules.

### Pushing content to submodules

If content inside a submodule (for example, a /paper/ folder) is changed from the parent, then these changes can be pushed to github by:
1. first, change directories to inside the submodule (or if using github desktop, switch to the submodule), and stage and push changes;
2. second, change directories to the parent repository, and stage and push changes.

Alternatively, this can be accomplished from the parent directory with an alias `spush`, which can be set up by 
```
git config alias.spush 'push --recurse-submodules=on-demand'
```

### Removing submodules

If a submodule ever needs to be removed from a project, do so using the following three steps ([source](https://stackoverflow.com/a/36593218)):

1. Remove the submodule entry from .git/config
    ```
    git submodule deinit -f path/to/submodule
    ```
2. Remove the submodule directory from the superproject's .git/modules directory
    ```
    rm -rf .git/modules/path/to/submodule
    ```
3.  Remove the entry in .gitmodules and remove the submodule directory located at path/to/submodule
    ```
    git rm -f path/to/submodule
    ``` 



##  Setting up SSL access to the git repo on the BNR dashboard server.

1.  Create a SSH key.  See Github instructions [here](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).  Do so from your home directory (e.g., /andrew/) and accept the default save location (which will be something like `/andrew/.ssh/id_ed25519`).  
    ```
    $ ssh-keygen -t ed25519 -C "your_email@example.com"
    ```
    When prompted, create a passphrase (e.g., do not leave blank) so that this key can only be used by you.

2.  Add the SSH key to the SSH agent

    1. Start the ssh-agent in the background
    ```
    eval "$(ssh-agent -s)"
    ```

    2. Add the SSH private key to the ssh-agent.  
    ```
    ssh-add ~/.ssh/id_ed25519
    ```
    You should be prompted to enter your password.


3.   Add the new SSH key to your github account.  

    1. Copy the contents of your public key.  For instance, you can use the Nano text editor to do so
    ```
    $ nano ~/.ssh/id_ed25519.pub
    ```
    This opens the contents of the file, that you can then copy and paste. 

    2.    Follow instructions [here](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) to add these details to a new SSH key on your Github account.


4.  Configure the `dashboard` repository to work with SSH.  To do so globally, use
    ```
    git config --global url.ssh://git@github.com/.insteadOf https://github.com/
    ```
    Check that this has worked correctly by investigating your global `.gitconfig` file. Type:
    ```
    nano ~/.gitconfig
    ```
    and you should see (among other things) the following:
    ```
    [url "ssh://git@github.com/"]
        insteadOf = https://github.com/
    ```
    Note that it is important that either _both_ URLs include a trailing slash ("/") or _neither_ URL includes a trailing slash, but these must be consistent or you will get an error.

    