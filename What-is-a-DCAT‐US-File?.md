# Creating DCAT-US JSON Files for Data Packages
Use this method if you are going through the CURATE(D) workflow normally for 1 dataset and you wish to create a DCAT-US file by hand. 

[DCAT-US_Template.json](https://github.com/user-attachments/files/18892265/DCAT-US_Template.json)

## DCAT-US Version 1 with JSON-LD Elements
[DCAT-US](https://resources.data.gov/resources/dcat-us/) "is the standardized metadata specification for describing all datasets and APIs within a government agency’s comprehensive data inventory. It was formerly known as the Project Open Data Metadata Schema. The standard is based on the international W3C DCAT specification and is used by agencies to compile their dataset listings for inclusion on Data.gov. Under the OPEN Government Data Act and the Open Data Policy, federal agencies are required to publish an enterprise data inventory, provided as a JSON file, using the standard DCAT-US metadata schema and hosted on an agency’s website at agency.gov/data.json. DCAT-US is currently in use by most federal agencies as well as by many state and local governments." ([Data standards | resources.data.gov](https://resources.data.gov/standards/catalog/dcat-us/)). 


The current template uses a combination of JSON and JSON Linked-Data (JSON-LD) elements. These elements can be crosswalked from NTL Dublin Core Metadata to DCAT-US with this guide. The goal of the DCAT-US file is to not only be human and machine readable, but to also provide the most about of data possible about a specific dataset.

***

### JSON vs. JSON-LD: What's the Difference?

JSON and JSON-LD are Java Script Object Notation (JSON) Files that are able to store and transport data. Unlike XML, which uses markup language tags "<>" and slashes "/" to assign element values, JSON uses a much simpler approach of object/definition format for most elements.

`"Object": "Definition",`
Read more about JSON Objects [Here.](https://www.w3schools.com/js/js_json.asp)

**Java Script Object Notation Linked Data** (JSON-LD) files are similar to JSON files. JSON-LD files and elements are a JSON based format to serialize Linked Data. It is primarily intended to be a way to use Linked Data in Web-based programming environments, to build interoperable Web services, and to store Linked Data in JSON-based storage engines. For the case of DCAT-US, it serializes data elements and tells the machine how to interpret that element against defined standards. A quick example: 

`"@type": "dcat:Dataset",`

The "@type" JSON-LD element tells the machine that this JSON object conforms to the W3C definition of a dataset and links here: https://www.w3.org/ns/dcat#Dataset

Read more about JSON-LD Objects [Here.](https://www.w3.org/TR/json-ld11/)

_Spotting the Difference_
The quickest way to distinguish JSON-LD elements from JSON elements is to look for the "@" symbol. Only Linked Data elements contain an "@" symbol as they link to where the element description and specifications are "at."

## Creating a DCAT-US File
Creating and modifying DCAT-US files for each data package is easy once you get some practice. We have created and optimized a template that is easy to reuse. In addition, DCAT-US does provide a validation file/link to ensure that all the elements are used correctly according to the schema. 

JSON files can be written in many program editors, but more tools, functions, and automations can be unlocked by using VS Code. Ensure you have VS Code and all its required extensions installed before beginning this process. Additionally, ensure you have added the DCAT-US schema as the validation schema. By having the validation schema, you can validate the values for each element, ensuring you are compliant with the schema. Additionally, upon hovering over most elements, VS provides the definition for that element based off of the schema definition. For instructions on adding the validation schema, following the instructions in the following PDF.

[Validating DCAT-US in VS Code.pdf](https://github.com/user-attachments/files/18892291/Validating.DCAT-US.in.VS.Code.pdf)

## Getting Started
Now that you have started cataloging your dataset and inspected the dataset files and contents, it is time to write your DCAT-US File. Please view the DCAT-US JSON file below. Notes will be in **Bold Text**. Values that you will need to add/replace will be in `Italicized Text`. For definitions on what each object means, consult the [DCAT-US version 1.1 Schema Page](https://resources.data.gov/resources/dcat-us/).

## Quick List of Elements You Need to Change for Each File
* * @id
* Description
* Distribution
* accessURL
* Description
* Format
* MediaType
* Title
* Identifier
* IsPartOf
* Issued
* Keyword
* LandingPage
* License
* Modified
* Publisher
* SubOrganization Name
* References
* Rights
* Spatial
* Title
* WebService

## DCAT-US File

{  
    "$schema": "https://resources.data.gov/schemas/dcat-us/v1.1/schema/catalog.json", **JSON-LD Element: Leads to Schema LD Structure**  
    "conformsTo": "https://project-open-data.cio.gov/v1.1/schema", **JSON Element: Leads to Schema Page**  
    "@type": "dcat:Catalog", **JSON-LD Element: Describes this file as a catalog. Leads to Catalog Namespace http://www.w3.org/ns/dcat#Catalog**  
    "@context": "https://project-open-data.cio.gov/v1.1/schema/catalog.jsonld", **JSON-LD Element: Maps each linked data point to its element descriptor. It's how the computer knows publisher is taken from the Dublin Core Publisher element.**  
    "@id": "https://ntlrepository.blob.core.windows.net/lib/102000/102100/102187/102187.json",   **JSON-LD Element: This element leads to the JSON-LD Node Identifier of the Catalog. This should be the URL of the data.json file itself.** _Note: The red part of the URL is what you will change. It is the blob.core link that is generated when you ingest the JSON file. Links are always generated by [thousands place]/[hundreds place]/[record number][file name.json]. The JSON file named DCAT-US_TEST.json for the record {106738} would have the following URI 106000/106700/106738/DCAT-US_TEST.json. _  
    "dataset": [ **JSON Element: This line signals the end of the name space. This is now the actual object.**  
        {  
            "@type": "dcat:Dataset", **JSON-LD Element: This signals to the computer that this is describing a dataset.**  
            "accessLevel": "public", **JSON Element: This element describes the availability of the dataset: public, restricted public, or non-public. It should always be public.**  
            "bureauCode": [  
                "021:04" **JSON Element: This code shows USDOT made/funded the dataset.**  
            ],  
          "contactPoint": {  
                "fn": "National Transportation Library Data Curator", **JSON Element: This describes the full name of the dataset contact point. This will always be the generic data curator role.**  
                "hasEmail": "mailto:ntldatacurator@dot.gov", **JSON Element: This is the email of the NTL Data Curator.**  
                "@type": "vcard:Contact" **JSON-LD Element: This element tells the computer that this is an email in the "mailto:[email]" format.**  
            },  
            "dataQuality": true, **JSON Element: This describes whether the dataset quality meets NTL qualifications**  
            "description": "Traffic and air pollution pose significant challenges to environmental sustainability in the South Coast Air Basin, particularly in urban areas like Riverside, California, where major highways contribute to high levels of background air pollution. This study investigates the impact of traffic-related air pollutants, specifically NO2 and PM2.5, in Riverside's Innovation Corridor, a six-mile roadway serving key urban centers and logistics activities. Utilizing a low-cost, measurement-based approach over a one-year period, the researchers employed gradient-boosted regression trees to model pollutant concentrations based on traffic and meteorological conditions. Preliminary findings indicate that background PM2.5 and relative humidity are crucial drivers for local PM2.5 levels, while NO2 concentrations are influenced by daily traffic patterns. The study confirms that NO2, a primary pollutant, is closely linked to daily activity, whereas PM2.5 is influenced by regional trends and local meteorology. These insights suggest that pollution reduction strategies should focus on NO2 emissions while also considering the complex dynamics of PM2.5. The study highlights the need for further investigation into the sources of NO2 and the effectiveness of proposed traffic interventions in improving local air quality. Future analyses will aim to evaluate the impact of modifications in traffic patterns on pollutant levels along the corridor.", J**SON Element: This is the abstract for the dataset.** _Note: This will be the project/report abstract usually, unless the dataset abstract is better. I don't include the file information paragraph._  
            "distribution": [ **JSON Element: This array contains information on every file in the dataset. If your dataset contains many files, skip this section and go the LibGuide on autogenerating DCAT-US Files.**  
                {  
                    "@type": "dcat:Distribution", **JSON-LD Element: This element tells the computer that this section is describing the contents of the dataset.**  
                    "accessURL": "https://doi.org/10.6078/D1K992", **JSON Element: This is the DOI for the dataset.** _Note: Replace this with the DOI of the dataset. I use Find and Replace/Control + H to quickly replace all the DOI fields._  
                    "description": "Data file for this project.", **JSON Element: Brief Description of the file.** _Note: Change the description to what makes sense/reflect the contents. _  
                    "format": "CSV", **JSON Element: Format of the file.** _Note: Change to the file's format_  
                    "mediaType": "application/vnd.ms-excel", **JSON Element: The IANA Media Type of this file. If you are unsure of the IANA Media Type, go the IANA Website: [iana.org/assignments/media-types/media-types.xhtml](https://www.iana.org/assignments/media-types/media-types.xhtml).** _Note: Change to the IANA Media Type of that file._  
                    "title": "20220408_NO2_Traffic.csv" **JSON Element: Title of the file. Includes the file ending.** _Note: Change to file name. If there are many files in the folder, open command prompt, change directories to that folder and type the following command: dir /s > filenames.txt. This command prints all the file names in that directory. _  
                },  
                {   
                    "@type": "dcat:Distribution", **JSON-LD Element: This element tells the computer that this section is describing the contents of the dataset.**  
                    "accessURL": "https://doi.org/10.6078/D1K992", J**SON Element: This is the DOI for the dataset.** _Note: This should already be replaced using find and replace_  
                    "description": "Data file for this project.", **JSON Element: Brief Description of the file.** _Note: Change the description to what makes sense/reflect the contents. _  
                    "format": "CSV", **JSON Element: Format of the file.** _Note: Change to the file's format_  
                    "mediaType": "application/vnd.ms-excel", **JSON Element: The IANA Media Type of this file. If you are unsure of the IANA Media Type, go the IANA Website: [iana.org/assignments/media-types/media-types.xhtml](https://www.iana.org/assignments/media-types/media-types.xhtml).** _Note: Change to the IANA Media Type of that file. _  
                    "title": "20220408_PM25_Traffic.csv" **JSON Element: Title of the file. Includes the file ending.** _Note: Change to file name. You should already have generated a filenames.txt file. _  
                },  
                {  
                    "@type": "dcat:Distribution", **JSON-LD Element: This element tells the computer that this section is describing the contents of the dataset.**  
                    "accessURL": "https://doi.org/10.6078/D1K992", **JSON Element: This is the DOI for the dataset.** _Note: This should already be replaced using find and replace_  
                    "description": "README file for the PM25 data file.", **JSON Element: Brief Description of the file.** _Note: Change the description to what makes sense/reflect the contents. _  
                    "format": "MD", **JSON Element: Format of the file.** _Note: Change to the file's format_  
                    "mediaType": "text/markdown", **JSON Element: The IANA Media Type of this file. If you are unsure of the IANA Media Type, go the IANA Website: [iana.org/assignments/media-types/media-types.xhtml](https://www.iana.org/assignments/media-types/media-types.xhtml).** _Note: Change to the IANA Media Type of that file. _  
                    "title": "README_PM25.md" **JSON Element: Title of the file. Includes the file ending.** _Note: Change to file name. You should already have generated a filenames.txt file. _  
                }  
            ],  
            "format": "ZIP", **JSON Element: Describes the format of the dataset which is a .zip file.**  
            "identifier": "https://doi.org/10.6078/D1K992", **JSON Element: dataset DOI.** _Note: This should already be replaced using find and replace_  
            "isPartOf": "https://doi.org/10.21949/1530855", **JSON Element: The Collection or Series DOI, whichever is narrower.** _Note: This should be changed to collection/series DOI_  
            "issued": "2023-02-06", **JSON Element: Publication date. ** _Note: Change to the publication date. _  
            "keyword": [ **JSON Element: All TRT terms for the record.** _Note: Use the TRT_Term_Cleanup.py/ for easy cleanup or TRT terms._  
                "Traffic", **JSON Element: TRT Term ** _Note: Change term_  
                "Air pollution", **JSON Element: TRT Term** _Note: Change term_  
                "Vehicle miles of travel", **JSON Element: TRT Term** _Note: Change term_  
                "Air quality", **JSON Element: TRT Term** _Note: Change term_  
                "Freight traffic", **JSON Element: TRT Term** _Note: Change term_  
            ],  
            "landingPage":  "https://datadryad.org/stash/dataset/doi:10.6078/D1K992", **JSON Element: Landing page, not DOI.** _Note: Change to landing page._  
            "language": [  
                "en-US" **JSON Element: The language of the dataset.**  
            ],  
            "license": "https://creativecommons.org/publicdomain/zero/1.0/", **JSON Element: The URI of the license.** _Note: Will change depending on license._  
            "modified": "2023-02-06", **JSON Element: The last modified date of the dataset.** _Note: Will be same as publication date unless it has been modified since publication._  
            "policyStatement": "This dataset was made public under the requirements enumerated in the U.S. Department of Transportation's 'Plan to Increase Public Access to the Results of Federally-Funded Scientific Research' Version 1.1 << https://doi.org/10.21949/1520559 >> and guidelines suggested by the DOT Public Access website << https://doi.org/10.21949/1503647 >>, in effect and current as of December 03, 2020.", **JSON Element: USDOT Public Access Policies paragraph.**  
            "policyURL": "https://doi.org/10.21949/1520559 , https://doi.org/10.21949/1503647", **JSON Element: USDOT Policy DOIs**  
            "programCode": [  
                "021:053" **JSON Element: Research within/funded by USDOT code**  
            ],  
            "publisher": { **JSON Element: Publisher nested structure.**  
                "@type": "org:Organization",** JSON-LD Element: This publisher is an organization. **  
                "name": "National Center for Sustainable Transportation (NCST)", **JSON Element: Publisher.** _Note: Replace with Publisher. For UTCs this is always the UTC._  
                "subOrganizationOf": {  
                    "@type": "org:Organization", **JSON-LD Element: This publisher is an organization. **  
                    "name": "University of California, Davis", _Note: Replace with next Publisher. For UTCs this is always the UTC's lead university._  
                    "subOrganizationOf": {  
                        "@type": "org:Organization", **JSON-LD Element: This publisher is an organization.**   
                        "name": "University Transportation Center (UTC) Program", _Note: Replace with next Publisher. For UTCs this is always the Program._  
                        "subOrganizationOf": {  
                            "@type": "org:Organization", **JSON-LD Element: This publisher is an organization.**   
                            "name": "Department of Transportation", _Note: Replace with next Publisher._   
                            "subOrganizationOf": {   
                                "@type": "org:Organization", **JSON-LD Element: This publisher is an organization.**  
                                "name": "U.S. Government" **JSON Element: Almost always U.S. Government last.** _Note: Replace with next Publisher. U.S. Government usually last_   
                            }  
                        }  
                    }  
                }  
            },  
            "references": [  
                "https://doi.org/10.7922/G27M0696", **JSON Element: reference.** _Note: DOI to report_  
                "https://rosap.ntl.bts.gov/view/dot/78542", **JSON Element: reference.** _Note: ROSA P URL of the report._  
                "https://dmptool.org/plans/54001" **JSON Element: reference.** _Note: DMP or additional related publications to the report/dataset._  
            ],  
            "rights": "This dataset is open access per USDOT funding. No restrictions on access or use. Users may share, copy, and redistribute in any medium.", **JSON Element: short rights statement.** _Note: Use this for public domanin/CC Zero 1.0. For CC 4.0 add "... in any medium with attribution."_  
            "spatial": "California, United States", J**SON Element: geographical information about dataset.** _Note: Use from report. Could also include GIS coordinates. Read documentation for more details._  
            "title": "Hyperlocal Monitoring of Traffic-Related Air Pollution to Assess Near-Term Impacts of Sustainable Transportation Interventions [supporting dataset]", **JSON Element: Title** _Note: Change to Title_  
            "webService": null **JSON Element: webservice URI to XML metadata.** _Note: Only change if Dataset is already published and has CDC number. The formula is "https://rosap.ntl.bts.gov/fedora/oai?verb=GetRecord&metadataPrefix=oai_dc&identifier=oai:dot.stacks:" + "dot:[fedora pid]. So the webService of the record "[Tolling Lessons Learned for Road Usage Charge [supporting dataset]](https://rosap.ntl.bts.gov/view/dot/79650)" is "https://rosap.ntl.bts.gov/fedora/oai?verb=GetRecord&metadataPrefix=oai_dc&identifier=oai:dot.stacks:dot:79650"_  
        }  
    ]  
}  


[102187.json](https://github.com/user-attachments/files/18892448/102187.json)


***


## Make Sure to Validate!!!!
When you have finished writing your DCAT-US file, make sure that the file is valid at the bottom right corner. It should look like this:

![picture_2](https://github.com/user-attachments/assets/e98d2050-c169-4266-9f49-1d703a6ddb53)

Additionally, make sure there are no warnings or errors. There should be all zeros in the bottom left corner. My 3 errors in this picture as false spelling warnings.

![validate snip](https://github.com/user-attachments/assets/bc6eecaf-777f-4582-b6d9-12806f33dcad)

***

## Using the Linked Data Extension in VS Code
Ensure you have the VS Code [Linked Data Extension](https://marketplace.visualstudio.com/items?itemName=Elsevier.linked-data) installed into your instance of VS Code before beginning. This extension is useful because it allows you to convert between JSON-LD, Turtle, RDF/XML, and N-Quads formats seamlessly. It also allows you to apply a JSON-LD frame to JSON-LD files, validate any RDF against a SHACL file, and run SPARQL queries directly on a file. Most of these features are not used by the Data Services team currently, as DCAT-US version 3 has been put on indefinite pause. However, there are some useful features that can be used today.

### Converting a JSON-LD Structure to the Expanded Document Form
One useful feature that JSON-LD data provides that plain JSON does not is the ability to link data and add context to metadata. After all, what good is a metadata schema if you can't describe the element and link to its exact context so both humans and machines can understand what you are describing. The [Expanded Document Form](https://www.w3.org/TR/json-ld11/#expanded-document-form) is an expanded form of your metadata file which shows what definition each element of the JSON file is linked to. For example, the expanded form informs humans and the computer that the element "Description" is linked to the definition "http://purl.org/dc/terms/description" and has the value of "The rapid development of information...". However, not all elements link to Dublin Core terms. For example, the term" Program Code" links to "https://project-open-data.cio.gov/v1.1/schema#programCode" and has the value of "021:053", which means research and technology within or funded by USDOT. 

To create a copy of your JSON File in Extended Document format, type the following keys:

`Ctrl + Alt + e`

This opens a new tab in VS Code with the Expanded Document Form your JSON file. Below is a copy of this expanded form of the above 102187 JSON file so you can compare the differences. 

[102187_Expanded_Document_form.json](https://github.com/user-attachments/files/18892522/102187_Expanded_Document_form.json)

### Converting a JSON-LD file to RDF/XML Format
Another useful feature is the ability to instantly convert DCAT-US JSON files to the RDF/XML format. While XML is not valid DCAT-US, this exercise could be useful to someone who is more familiar with XML and would like to understand the elements in that form before jumping into JSON. Additionally, this could be useful to translate DataCite JSON files into XML format. If at any time in the future Data Services uses XML, this feature will be useful in translating that XML to other formats, such as JSON-LD, Turtle, or N-Quads.

To create a copy of your JSON File in RDF/XML format, type the following keys:

`Ctrl + Alt + r`

This opens a new tab in VS Code with the RDF/XML Format of your JSON file. Below is a copy of this XML form of the above 102187 JSON file so you can compare the differences. To clean up the XML file so that is it readable, go to the top search bar of VS Code and type:

`>XML Tools: Format as XML`

Through VS Code Settings, you can set the settings so that "XML Tools: Format as XML" is the default formatting for all XML documents. With this setting enabled, you can then right click the XML and select format to easily format the file.












