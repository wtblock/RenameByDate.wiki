# Welcome to the RenameByDate wiki!
A Windows command line program to rename file(s) using the given date or by the "Date Taken" metadata. 

If date information is provided, the time portion comes from the "Date Taken" if available, otherwise the modification time is used. Also a "Corrected" folder will be created with the same filenames, but these files will have their "Date Taken" metadata set to match the renamed file.

> **NOTE:** it should be noted the renaming does take place in the original folder to allow the contents of the "Corrected" folder to be copied back over the originals. Another special case is when no date parameters are supplied, in which case no "Corrected" folder is created, the original files are simply renamed by the "Date Taken" if available and nothing changes if "Date Taken" is not available. Since the original file's "Date Taken" is not modified, a mistake in renaming can easily be corrected by running the program again with no date parameters on the affected folders.

If no date information is supplied, the date and time come from the "Date Taken" and will error out if no "Date Taken" is available. The file format is: "YYYY_MM_DD_HH_MM_SS" to create files that will sort correctly by the "Date Taken".

***
## Usage
Executing the program with no parameters will display usage information:

![Displaying usage information](http://www.wtblock.org/images/save/RenameByDateUsage.jpg)

***
## Scenarios
Renaming files by their "Date Taken" is common in modern digital cameras which allows the image files to be sorted correctly by "Date Taken". There are however scenarios where this is not done that requires RenameByDate:

* Older photographs taken by earlier camera models tended to use a prefix followed by number which was incremented for each photograph.
* Taking photographs with a modern camera of a photo album (the "Date Taken" will not be the same as the event).
* For whatever reason, I have several sets of professional photographs that do not have any "Date Taken" metadata.
* The digital camera did not have the correct date and time set when the photograph was taken.

***
## Examples
The following are some examples of use cases.

***
### "Date Taken" is wrong
Here is an example of the case where the date and time were not setup correctly in an older digital camera:

![Date not set in camera](http://www.wtblock.org/images/save/RenameByDateExample1a.jpg)

Running the command line with a wild card only affects one of the files:

![Running with a wild card](http://www.wtblock.org/images/save/RenameByDateRun1.jpg)

This is what the folder looks like now:

![Folder results](http://www.wtblock.org/images/save/RenameByDateResult1a.jpg)

* One of the files was renamed as expected, but its "Date Taken" has not changed.
* There is a new folder called "Corrected"

The "Corrected" folder has a copy of the renamed file that does have the "Date Taken" updated:

![The corrected folder](http://www.wtblock.org/images/save/RenameByDateCorrected.jpg)

> **NOTE:** Since running the program without wild cards will recursively modify sub-directories, changing metadata is not committed to the original filename. In my case, I have about 30,000 files in my family album and making a simple mistake in folder name could be a disaster by changing the "Date Taken" in an entire tree of photographs. That actually happened to me, but I closed the command prompt quickly enough to avoid a major setback. In this example, since the "Date Taken" was changed to expected value, I will move it to the original folder.

> **ALSO:** it should be noted the renaming does take place in the original folder to allow the contents of the "Corrected" folder to be copied back over the originals. Another special case is when no date parameters are supplied, in which case no "Corrected" folder is created, the original files are simply renamed by the "Date Taken" if available and nothing changes if "Date Taken" is not available. Since the original file's "Date Taken" is not modified, a mistake in renaming can easily be corrected by running the program again with no date parameters on the affected folders.

***
### Missing "Date Taken"
When the image's "Date Taken" is missing completely, you can add a date to the command line and the time will come from the modification time:

![Missing "Date Taken"](http://www.wtblock.org/images/save/RenameByDateExample2.jpg)

There are two image files where one has the "Date Taken" because Joe's camera was correctly setup and Mark's image that is missing the "Date Taken" metadata. The modification date and time for Mark's image is the following day with respect to Joe's image. Since we images are very similar, it is likely that they were taken around the same time. RenameByDate can set the "Date Taken" using the given date parameters, but will use the modification time. As in the previous example, the corrected file will be in the "Corrected" sub-folder.

The following command line will set the date of Mark's image to match the date of Joe's image, but will use the modification time (this is necessary for bulk changes since they cannot all be named the same if we provided a hard coded time):

![Command line for the second example](http://www.wtblock.org/images/save/RenameByDateRun2a.jpg)

Since I used a wild card, only Mark's image was processed. After copying the image from the "Corrected" folder, this is the result:

![Result of the second example after copying the file from Corrected folder](http://www.wtblock.org/images/save/RenameByDateResult2.jpg)

Mark's image is renamed to use the "Date Taken" information and the "Date Taken" metadata is now present.

Since we know time-of-day in the "Date Taken" should match Joe's photograph, another program on my GitHub site is [DeltaDateTaken](https://github.com/wtblock/DeltaDateTaken/wiki) that can calculate the difference in hours between the two images:

![Calculating the difference in time between the two images](http://www.wtblock.org/images/save/DeltaDateTakenExample2.jpg)

The difference in time calculated is 3.732778 hours, which means we need to add this much time to Mark's image to match Joe's "Date Taken".

This can be done with another program I have on GitHub called [OffsetHours](https://github.com/wtblock/OffsetHours/wiki) which is illustrated below:

![Mitigating the difference in time](http://www.wtblock.org/images/save/OffsetHoursMitigation2.jpg)

In the above command line a specific filename was given instead of a wild card, so we did not add any time to Joe's image. The corrected image is again in the "Corrected" folder and after copying to the original folder, we have this:

![The two images are now time and date aligned](http://www.wtblock.org/images/save/RenameByDateResult2a.jpg)

The "Date Taken" values are now identical between the two files.

If we rerun the RenameByDate program without any date parameter, both files will be correctly renamed to match the "Date Taken":

![Both images are renamed by "Date Taken"](http://www.wtblock.org/images/save/RenameByDateRun2b.jpg)

Here is the what the folder looks like:

![Both files are renamed to reflect the "Date Taken"](http://www.wtblock.org/images/save/RenameByDateResult2b.jpg)

Since both files have the same "Date Taken", the second file has "_02" added to the name to keep the filenames unique.

***
## Conclusion
While curating my family photographs, which as I mentioned above includes more than 30,000 photographs, I was able to locate numerous duplications. In the old days, automatic uploads from camera phones to the cloud would automatically reduce the image's resolution. After I stopped using a phone, I uploaded its images directly to the cloud at full resolution. Renaming the files consistently between the camera roll and the previously uploaded files made it easy to identify these overlaps because the files were named by date and my files are organized by date. When I went to put the newly uploaded files into their proper place by date, I was able to replace the low resolution versions with the newly uploaded high resolution versions.

Mitigating "Date Taken" issues can be assisted by these other programs on my GitHub site:

* [DeltaDateTaken](https://github.com/wtblock/DeltaDateTaken)...finds the difference in hours between two image's "Date Taken" metadata.
* [OffsetHours](https://github.com/wtblock/OffsetHours)...will use the value found above to correct the "Date Taken" of image files.
* [ReadDateTaken](https://github.com/wtblock/ReadDateTaken)...will set the "Date Taken" by reading encoded date and time from the image filename.
* [FindMissingDateTaken](https://github.com/wtblock/FindMissingDateTaken)...will search given directory tree for images with missing "Date Taken" metadata.

***