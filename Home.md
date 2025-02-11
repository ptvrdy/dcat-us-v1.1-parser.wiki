# Welcome to the dcat-us-v1.1-parser wiki!

Read the documentation on the right navigation sidebar to understand the program, how to set it up for your local instance, and how to optimally use the program.

## Introduction to Creating Bulk DCAT-US Files and Using the Quick Distribution Program
Use this method if you have many DCAT-US files to create OR if your dataset has 10+ files and you don't want to manually write the distribution section. This program is also useful for when you are remediating a whole series, such as the Air Carrier Traffic Statistics, and you already have workroom metadata completed.

### What is this Method For?
This method works for any DCAT-US file for any institution. If this program were to be adopted by other agencies. minimal changes to bureau code and program would need to be made.

## Program Overview
Creating a DCAT-US file can create a lot of work for the data curator. Because the information is translated from the workroom record, if a spreadsheet of the metadata already exists, this would be an easier method. Additionally, if many DCAT-US files need to be made, this would be an easy way to make those files, especially if that share information such as collection, series, publisher, etc. Lastly, the quick distribution sub program is a simplified version of the DCAT-US Parser that only runs the distribution function. This is useful if you receive a UTC dataset with 27,000 files, as I did in January 2025. 

For the Main DCAT-US Parser Program the Workflow is as Follows:
1. Make or export a metadata spreadsheet for the objects you wish to create a DCAT-US file for or create your own from scratch
2. Add "extension" values for distribution and other methods
3. Run the DCAT-US parser program
4. Check DCAT-US files for errors and validation

For the Distribution Quickrun Program
1. Navigate to your dataset folder
2. Open command prompt and change the directory to that dataset folder
3. Type "dir /s > filenames.txt" to retrieve every file name in that folder. This may take a while
4. Open Excel, paste the contents of filenames.txt into column A, and clean the file names to remove folders and file paths so only the filenames are left
5. Add extension.distribution.title1 --> number of files headings and autofill column b
6. Transform both columns into rows
7. Run the Quick Distribution program
8. Supply the Dataset DOI
9. Check the DCAT-US distribution for errors
10. Add the distribution to your DCAT-US file