# Using File_Definitions.json for Default Descriptions

File_definitions.json is a JSON file that contains all the file definitions and usage instructions for a particular file. It is web scraped from the [National Transportation Library File Format Dictionary](https://transportation.libguides.com/researchdatamanagement/fileformatdictionary) that is maintained by National Transportation Library Data Services. This file format dictionary is meant to aid the public in informing them on what each file is, what programs it is associated with, and how to open the file. It also links out to an external site that defines the file format. This dictionary is useful for creating DCAT-US files and the distribution element as it provides an easy way for data curators to provide descriptions for each file easily. The DCAT-US parser problem does allow for custom descriptions of file through its "extension.distribution.description.{number}" heading, but the file_definitions.json file allows there to be a default file description if the author or data curator does not provide one.

## Running Scrape.py

Scrape.py is a basic python script that scrapes the [National Transportation Library File Format Dictionary](https://transportation.libguides.com/researchdatamanagement/fileformatdictionary) for new additions and edits to the file format dictionary. This script creates a new copy of the file_definitions.json file so that the data curator and user can have the most up-to-date file desciptions. Running this script is simple. Open command prompt and type the command:

`cd /d {address of your local instance of dcat-us parser}`

Then type the following command:

`python scrape.py`

This script will then generate a new version of the file_definitions.json file to replace your existing file.

## Modifying the update_definitions.sh and run_definitions_update.bat files

If you are an intermediate coder and familiar with GitHub, you may wish to fork this repository to create your own instance. By creating your own instance you can modify definitions in the file_definitions.json file, you can modify headings in the CSV and post_proccesses.py file, and you can make any other adjustments you deem necessary for your use at your own organization. If you fork the repository, you can create your own instance of the repository that you can use and update with your own changes. This includes the maintenance of your own file_definitions.json file. You can modify the update_definitions.sh GitBash file so that you can automate the upkeep of your file_definitions.json file. When running update_definitions.sh, it runs scrape.py, checks for changes, and if there are changes, updates the local file and the file in your GitHub repository. It even commits and syncs this change for you with a date stamp for the commit message.

Additionally, if you would like to make it even more seemly to update the file_definitions.json file to the changes made in the [National Transportation Library File Format Dictionary](https://transportation.libguides.com/researchdatamanagement/fileformatdictionary), then you can configure the run_definitions_update.bat file to your local instance of dcat-us parser. Once configured, when double clicking the bat file, it will run the update_definiotions.sh file for you, updating your local instance and GitHub instance of file_definitions.json with the click of your mouse. While the setup may take time to understand, standardizing your files across the [National Transportation Library File Format Dictionary](https://transportation.libguides.com/researchdatamanagement/fileformatdictionary), your local instance, and your GitHub repository with the click of a bat file eases the burden of file version management. 