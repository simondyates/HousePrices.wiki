* Obvious but: nobody commits any changes into folders named after other team members
* the **QA** folder is where we put code that we agree we want to use as a core part of the project and which has been checked by another team member.  The person who does the checking should do the commit into QA with a comment that includes the name of the author of the code
* the **rawData** folder contains *only* untouched original data
* the **derivedData** folder is written to by scripts which have been committed to the **QA** folder.  Prior to this they should write to a folder in the user's directory.  Amending this is the final part of the QA review.
* please generously comment any code that you expect another team member will want to read