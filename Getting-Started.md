# GitHub Project and Creating your Local Instance

Link to GitHub: [https://github.com/ptvrdy/dcat-us-v1.1-parser](https://github.com/ptvrdy/dcat-us-v1.1-parser)

The GitHub repository contains all my code and an instructional README on how to use this program. Copy this code to your system by cloning the repository or download the repository as a .zip file. Extract this file in a place you will remember.

![Download zip](https://github.com/user-attachments/assets/21d2466d-11f3-4b0d-a551-8172aebf5800)

# File Contents

<table class="table table-bordered" style="border: 1px solid rgb(221, 221, 221);">
	<thead>
		<tr>
			<th class="ck_border" scope="col" style="border: 1px solid rgb(221, 221, 221); text-align: center;"><span style="font-size:16px;"><strong>File Name</strong></span></th>
			<th class="ck_border" scope="col" style="border: 1px solid rgb(221, 221, 221); text-align: center;"><span style="font-size:16px;">File Description</span></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">LICENSE</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">The CC-BY-4.0 License file.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">README.md</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">The REAMDE file of the project for GitHub</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">_start.bat</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This is the start button for the program. With configuration to where your local instance is located, it works to skip of the &quot;cd /d {directory location}&quot; step.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">collections_and_file_types.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This file contains collection information and file type information that is used for the main python file.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">dcat-us-parser.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This is the main python file for this project. It contains all of the project&#39;s code.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">distribution_quickrun.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This python file is the quick run of the program that only maps files to distribution.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">processing_columns.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This file maps each input column to its output DCAT-US format.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">file_definitions.json</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);">
			<p><span style="font-size:16px;">This file contains all the definitions from the&nbsp;<a href="https://transportation.libguides.com/researchdatamanagement/fileformatdictionary" target="_blank">File Formats Dictionary LibGuide</a>. It is structed in the JSON format and converted into a python dictionary by the program. It is created through the scrape.py file.</span></p>
			</td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">run_definitions_update.bat</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This file is a Windows Bat file that runs &#39;update_definitions.sh.&#39; Once configured to your local instance, it offers a &quot;one-click solution&quot; to easily update &#39;file_definitions.json&#39; if there have been any updates to the&nbsp;<a href="https://transportation.libguides.com/researchdatamanagement/fileformatdictionary" target="_blank">File Formats Dictionary LibGuide</a>.&nbsp;</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">scrape.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This python file scrapes&nbsp;<a href="https://transportation.libguides.com/researchdatamanagement/fileformatdictionary" target="_blank">File Formats Dictionary LibGuide</a>&nbsp;and saves it as a JSON object called file_definitions.json.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">update_definitions.sh</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This file runs scrape.py and creates a new, temporary file_definions.json file. If there have been any changes or additions to the&nbsp;<a href="https://transportation.libguides.com/researchdatamanagement/fileformatdictionary" target="_blank">File Formats Dictionary LibGuide</a>, it saves the new file as file_definitions.json, overwriting the original. Then it updates the GitHub repository with the new file_definitions.json file.</span></td>
		</tr>
		<tr>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">file_cleaup.py</span></td>
			<td class="ck_border" style="border: 1px solid rgb(221, 221, 221);"><span style="font-size:16px;">This file cleans up filename.txt files that were created in command prompt using the command &quot;dir /s &gt; filenames.txt.&quot; These files contain directory information, folder information, and every file name and path of the dataset package.</span></td>
		</tr>
	</tbody>
</table>

