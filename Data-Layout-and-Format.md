# Data File Layout and Format
Inorder for the program to read the file with the data in it, it needs to be *very* specific.
It currently uses a python package called *shelves*, and this allow the storing of the data over new sessions of this program, so that if you were to stop or kill a session, the data that you inputted would still be there for the next time if you need to come back to it.

## Key phrases that are used
* \'-dep-\' refers to dependent variable, the variable that you are measuring
* \'-indep-\' refers to independent variable, the variable which you are changing and is having an impact on the dependent variable