* Obvious but: nobody commits any changes into folders named after other team members
* the **QA** folder is where we put code that we agree we want to use as a core part of the project and which has been checked by another team member.  The person who does the checking should do the commit into QA with a comment that includes the name of the author of the code
* the **rawData** folder contains *only* untouched original data
* the **derivedData** folder is written to by scripts which have been committed to the **QA** folder.  Prior to this they should write to a folder in the user's directory.  Amending this is the final part of the QA review.
* please generously comment any code that you expect another team member will want to read

## Jupyter Notebooks
You might get the following error:
`unreadable notebook jsonerror notebook does not appear to be json`

What has probably happened is the following
* somebody else on the team has opened your notebook and calc'd it a few times
* at some point they pressed 'Save and Checkpoint'
* git then identified the file as having been changed.  This will happen *even if you change nothing at all in the cells*.  The reason is that ipynb are JSON files and contain lots of extra information e.g. the number of times a cell has been calcd.  These will change in the JSON file if all you do is open, calc and save.
* the person then ran git -A and git commit and git push, creating another version of the file
* git will then go into the file and insert conflict resolution markers.  This makes the file unopenable in jupyter notebook
* this can be fixed by opening the ipynb in an editor and removing the git markers.  **It's a bit laborious**
* please if you're going to look at somebody else's ipynb *make sure you don't commit 'changes' to git*

My other suggestion would be: jupyter notebook isn't really a good environment for writing Python.  I recommend [PyCharm Community](https://www.jetbrains.com/pycharm/download/#section=mac)