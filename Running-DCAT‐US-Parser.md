# Running Instructions DCAT‐US Parser

To run this program, navigate to the folder where you saved a copy of the GitHub repository. In the following steps, we will use command prompt to run this program.

## Step 1: Copy the dcat-us-parser Program Folder Address

Command prompt does not automatically know where and what you need to run, so you need to change your directory to the program folder. To do this, go to the file explorer and open the program folder. Then right click the folder in the address bar and click "copy address."

![copy_address_dcat_parser](https://github.com/user-attachments/assets/eea242bb-ffe3-4c23-a455-d689ca941bc9)

## Step 2: Navigate to the dcat-us-parser Program in Command Prompt

Next, open Command Prompt and type the following command

`cd /d [insert copied address here] `

For me this looks like:

`cd /d C:\source\repos\dcat-us-v1.1-parser`

![cd dcat-parser](https://github.com/user-attachments/assets/64276fb5-f849-4c91-bcbe-cd1263eb24b4)

## Step 3: Run the dcat-us-parser Program

After you have navigated to the dcat-us-parser program folder in command prompt, you need to run the python program. To run a python file in command prompt, you need to type the following:

`python [the name of the python file] [the name of the csv you wish to convert]`

For me this looks like:

`python dcat-us-parser.py Test_full_program.csv`

![run_program_dcat_parser](https://github.com/user-attachments/assets/0a2a2b41-37b3-4676-bea6-93b120ee55c1)

## Step 4: Program Start, Transformation, and Verifying Row 1

After running the program, a small "Welcome to DCAT-US Parser!" Message appears demonstrating that the program is running correctly.

![welcome_screen_dcat_parser](https://github.com/user-attachments/assets/8ea4fe0a-a8fb-48d0-9fa0-1c8ad7939af1)

The program then prints "Starting File Reader: [the name of the CSV you are transforming" to log that the program is translating that CSV. Below that, it prints "Now beginning transformation process..." to signal that it is starting to go through the functions in the 'post_processes.py' file.

After completing all the transformations in 'post_processes.py', the program then takes the 1st data row of the CSV and prints its translation to the DCAT-US JSON format for your review. Review this record carefully to ensure all of your fields translated from the CSV to the JSON format correctly.

![dcat-us_test_row1_part1](https://github.com/user-attachments/assets/4536e832-7b68-4859-ab8c-6ec1aebad3c1)

If you are unsure that the JSON is valid, copy and paste the JSON object into a blank JSON file and validate against the DCAT-US schema. If you are unsure how to validate against the DCAT-US Schema. READ the PDF file below. If the DCAT-US translation is valid, then type "y" at "Does the above look good?" or "n" if invalid.

![above_look_good_dcat_parser](https://github.com/user-attachments/assets/4cd75062-646d-464a-af62-8e279cbd2be1)

***
<img src="https://github.com/user-attachments/assets/7bb1fbc3-8da3-4245-b21c-339b7cc8e882" alt="drawing" width="40"/> [Validating DCAT-US in VS Code.pdf](https://github.com/user-attachments/files/18756776/Validating.DCAT-US.in.VS.Code.pdf)
***

## Step 5: Translating All Rows to DCAT-US

After the user validates that the sample provided by the dcat-us-parser program is correct, the program then translates each additional row of the CSV to individual DCAT-US files. This is signaled by the program writing "Starting Output Write: {Name of JSON File included in the CSV/Untiled1}." When the program is finished, it prints "Done !" and then quits. If any error prints instead, check your logs to resolve the issue. If you can't resolve the issue, contact me to set up time to troubleshoot with you. 

![done!_dcat_parser](https://github.com/user-attachments/assets/ab54d72b-7825-4c38-bd36-5148a6253e38)