# Using the Quick Distribution Method

Unlike using the full program, quick distribution maps only the "distribution" field of the DCAT-US file. This program is especially useful for when you are working on an individual dataset and can easily fill out the DCAT-US file yourself, but the dataset has too many files to write the distribution easily. For example, if you are working on a UTC dataset with over 500 CSV and other miscellaneous files, this program allows you to easily write the distribution entry without wasting your time writing it yourself. Programmatically writing the distribution element saves you time and makes data curating more efficient. 


To prepare your CSV file, first navigate to the folder that contains all your dataset files. If you dataset files are all in one folder, change your directory to that folder in command prompt:

`cd /d [address of the file that contains the data]`

And then write the following command:

`dir /b > filenames.txt`

This function prints all the filenames of each file in that folder


If your dataset contains many folders, you must do a different command. Navigate to the topmost folder in command prompt:

`cd /d [top data folder]`

Then write the following command:

`dir /s > filenames.txt`

This function prints the entire file address of every file in that folder and every sub folder. 

## If you have just File Names

If you used the command "dir /b > filenames.txt", you will have just the file names. If you have just the file names, copy and paste all of those filenames into a blank Excel document starting in column A4. Then in cell "B4" type: "extension.distribution.title.1". Then, click the small square in the bottom right corner of the cell to autofill that text for each filenames cell. If you have 50 file names. then the last label next to that last file should be "extension.distribution.title.50"

![extension example](https://github.com/user-attachments/assets/3f303d76-1b59-414d-8c1f-5b918f05d241)

After forming your Excel sheet with all your file names and the correct labels, select all of your filenames in column A, copy the filenames, and right click cell A2. When you right click this cell, you should see a variety of pasting options. Select the transform option.

![transform right click](https://github.com/user-attachments/assets/0e5ba23a-4792-4cd1-bf09-5fdae64c070c)

This pasting option will take your data in column A and transform it from a column to a row. The data is now located in row 2 after being transformed from column A. Do this for both the file names and the extension labels. The extension labels should be in row 1 and the file names should be in row 2. 

![translated data](https://github.com/user-attachments/assets/ee94d56f-d90d-4176-8cc2-ea5b14332b31)

After translating your data from columns to rows, delete the original data you created in columns A and B. Then save your Excel spreadsheet as a CSV called "filenames.csv" in the folder where you keep the dcat-us parser program. 

## If you have the Entire File Path including File Names

If you used the command "dir /s > filenames.txt", you would have the full file path and the file names. Take that "filenames.txt" file and place it in your instance of the dcat-us parser program. Once the file is saved in your folder, open command prompt and change to the directory where your dcat-us parser program is located. 

`cd /d {file address of your dcat-us parser program}`

You will then use the program "file_cleanup.py" to clean up your filenames file and save it as a CSV. This program only works if your file is named "filenames.txt" so ensure your file is named properly. Once you are ready to transform your file names file, type the following command:

`python file_cleanup.py`

The program will then tell you how many files are in your dataset and save your CSV as "filenames.csv." Open this file and inspect the contents. Ensure row 1's "extension.distribution.title.{number}" accurately represents you total file count. Additionally ensure that all the files listed in row 2 are files you wish to include in the distribution. This should be all dataset files, but should not include any personal data curator notes, work by the data curator, or any files that will not belong in the final dataset package, Remember, this "distribution" function is supposed to describe the contents of the final data package, so be sure it only includes those files. 
