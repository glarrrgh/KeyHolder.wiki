# Keyholder
## History
KeyHolder was originally created so that I and my colleagues could have an inventory for all the physical keys we were responsible for in our work as security guards for a large mall. It was then called "KeyKeeper". but as KeyKeeper may be regarded as a trademark for a company creating storage for physical keys, and keyholder is a word that would be considered to be in the public domain, I renamed it to avoid problems. It is currently a very simple program. Originally it was created for python2, and does still show it in code. It is also using an old window package tkinter.tix, which is being phased out. But as of now, it works. 

## Installation:
The program was created for linux, but works fine in windows. The program need Python 3 to  run, and the reportlab module to export to pdf.

put the kyeholder.py file wherever you want it to work. For instance in a folder under documents. It will create files, like the database file and pdf exports in the same folder, so it really should be in its own folder. I will be streamlining this as soon as possible, but for now, this is how it needs to be.

Install python 3 from python.org. Open a command line in administrator mode and run "pip install reportlab". Reportlab is only needed for exporting to pdf, so that you may print out the lists. The program is not capable of printing out the document directly, so you export and then print the document with a pdf reader of your own choice.

## Configuration:
To change the title name on the pdf exports, change the location variable pretty much on top of the file. This will be fixed in future release.

## Usage:
py -3 keyholder.py
