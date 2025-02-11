# Checking CSV Headers
When preparing your CSV file for the DCAT-US Parser Program to create a full DCAT-US file for each row, it is important to ensure your spreadsheet is properly formatted. The correct headings are as follows:

1. Title
2. Personal Creator(s)
3. Personal Contributor(s)
4. Corp. Creator(s)
5. TRT Term(s)
6. Subject Keywords
7. Alternate Title
8. Corp. Publisher(s)
9. Publication Date
10. Language
11. Geographical Coverage
12. Format (NTL)
13. Resource Type (NTL)
14. Abstract
15. Digital Object Identifier
16. Collections
17. Is Part of
18. Rosap URL

Headings specific to my institution, such as Rosap URL, TRT Terms(s), Format, and Resource Type, should be adjusted to your institution before using this program. If using my headings, ensure you know what each heading means and translates to in the DCAT-US context. If changing the headings, please ensure you check both the main dcat-us-parser.py file and the processing__columns.py file. Studying processing_columns.py before you begin will put you on the right track to use this program correctly.

## Extension Headings
In addition to the Metadata Export headings, you as a user need to add "extension" headings. These headings are additions that you make in order for a DCAT-US file to be created. Extensions fall into 2 categories: description and title. These fields allow you to add the file names and file descriptions of each file in the dataset so they can be mapped to the DCAT-US distribution property. They are structured as follows:

`extension.distribution.description/title.number`

Thus, the description of the 5th file would have the heading:

`extension.distribution.description.5`

And thus, the file name for the 1st file would have the heading:

`extension.distribution.title.1`

Lastly, there is also "extension.outputfile" which is a heading that holds the final output file name you wish to give the json. For example, if row 2 has the "extension.outputfile" of "DCAT-US_Metadata_Air_Carrier_Traffic_Statistics_2014-12.json" that will be the name of that row's DCAT-US file. 