#  Overleaf

Default practice is to initialize any tex document on overleaf. 

* For substantial documents, these should be create/"owned" by someone with a premium subscription, as this allows some added functionality.
* Paper and presentation projects on overleaf should be set up to sync to standalone repositories (not existing repositories) on github. If there is both a paper and a corresponding presentation, default preference is to host them within the same overleaf project and switch back and forth by changing the 'main file' on overleaf.
* These standalone repositories can then be added as submodules of the parent project repository. This allows tables and figures to be exported directly to Overleaf within a common directory structure.

# Templates
* Templates for article and beamer format documents are provided in this repository. 
* The beamer template requires the 'hawthorne' style. The live version of this sits in another repository. This can be added as a submodule to the overleaf repo under /beamer/, or can be added just as a single file/folder. 
