# Welcome to the RenameByDate wiki!
A Windows command line program to rename file(s) using the given date or by the Date Taken metadata. 

If date information is provided, the time portion comes from the Date Taken if available, otherwise the modification time is used. Also a "Corrected" folder will be created with the same filenames, but these files will have their Date Taken metadata set to match the renamed file. 

If no date information is supplied, the date and time come from the Date Taken and will error out if no Date Taken is available. The file format is: "YYYY_MM_DD_HH_MM_SS" to create files that will sort correctly by the date taken.

## Usage
Executing the program with no parameters will display usage information:

![Displaying usage information](http://www.wtblock.org/images/save/RenameByDateUsage.jpg)

## Scenarios
Renaming files by their Date Taken is common in modern digital cameras which allows the image files to be sorted correctly by Date Taken. Their are however scenarios where this is not done that require RenameByDate:

* Older photographs taken by earlier camera models.
* Taking photographs with a modern camera of a photo album (the date taken will not be the same as the event).
* For whatever reason, I several sets of professional photographs that do not have any date taken metadata.
* The digital camera did not have the correct date and time set when the photograph was taken.

## Examples
Here is an example of the case where the date and were not setup correctly in an older digital camera:

![Date not set in camera](http://www.wtblock.org/images/save/RenameByDateExample1a.jpg)

Running the command line with a wild card only affects one of the files:

![Running with a wild card](http://www.wtblock.org/images/save/RenameByDateRun1.jpg)

This is what the folder looks like now:

![Folder results](http://www.wtblock.org/images/save/RenameByDateResult1a.jpg)

* One of the files was renamed as expected, but its Date Taken has not changed.
* There is a new folder called "Corrected"

The "Corrected" folder has a copy of the renamed file that does have the Date Taken updated:

![The corrected folder](http://www.wtblock.org/images/save/RenameByDateCorrected.jpg)


***
