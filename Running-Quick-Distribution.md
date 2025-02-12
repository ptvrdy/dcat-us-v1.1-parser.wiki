# Running Distribution Quickrun

Once you have your CSV with row 1 containing "extension.distribution.title.{number}" values and row 2 containing all your file names, you are ready to run the quick distribution function.

***
## Step 1: Navigate to DCAT-US Parser and Change Directories in Command Prompt

First navigate to your instance of dcat-up parser and change the directory to that folder or click "_start.bat" if you callibrated that file to your local instance. If not, copy the following command into command prompt to change the directory to your dcat-us parser program.

`cd /d [insert copied dcat-us parser program address here]`

***
## Step 2: Run distribution_quickrun.py

Next, run the distribution quickrun program by typing the following command:

python distribution_quickrun.py [csv that contains the file names here/filenames.csv]

The program will now run your csv file through the distribution_quickrun.py process. The program will display a "Welcome to DCAT-US Parser!" welcome message and begin the transformation process. 

![quickrun_start_screen](https://github.com/user-attachments/assets/3ccfe90f-66dc-4600-9e53-c24533009de1)

***

## Step 3: Provide the DOI for the Dataset

Next, the program will prompt you to provide the DOI for the dataset. This DOI will be used for the field "accessURL" in the distribution of each file.

![doi_provided](https://github.com/user-attachments/assets/2643c972-4fa2-429f-a3a9-38a0c05b1dc8)

***

## Step 4: Verify Distribution Mapping

After providing the DOI, the program will then show it's translation of each file from the file name to the full distribution field. The program automatically provides default information for description, and maps correctly to the correct format and IANA media type. Check each distribution to ensure that the program mapped each file name correctly, assigned it the correct format, IANA media type, and description. Also, ensure the DOI is correct. If everything looks correct, type "y" to verify that the contents are correct or "n" to abort the program to make adjustments.

![distribution_quick_verification](https://github.com/user-attachments/assets/b1e0aa24-27a7-484e-8064-bd8c2f6b0fcf)

***

## Step 5: Merging Distribution with your Prepared DCAT-US File

After selecting yes, that the contents in distribution are valid, the program then writes the output to a JSON file called "Untitled0.json". Open that file and remove the first bracket in row 1 and the last bracket in the last row. Add a "," comma to the last square bracket "]",

![first_bracket](https://github.com/user-attachments/assets/5eadb987-fbfb-401e-b176-608eebcb90ed)

![last_bracket_circled](https://github.com/user-attachments/assets/1d91435b-2691-48a1-a467-9caab87f567b)

Then copy and paste your distribution field into your preprepared DCAT-US file. You have now successfully mapped the distribution for your dataset. Be sure to validate the DCAT-US file to the DCAT-US schema to ensure compliance. If you are unsure whether you DCAT-US file is valid, please follow the instructions below on how to validate your DCAT-US file. 

***
<img src="https://github.com/user-attachments/assets/7bb1fbc3-8da3-4245-b21c-339b7cc8e882" alt="drawing" width="40"/> [Validating DCAT-US in VS Code.pdf](https://github.com/user-attachments/files/18756776/Validating.DCAT-US.in.VS.Code.pdf)
