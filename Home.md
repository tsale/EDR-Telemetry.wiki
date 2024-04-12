# Contribution Guidelines

Thank you for your interest in contributing to our project! We appreciate your efforts and time and welcome all kinds of contributions, whether you report an issue, make a feature request, or submit pull requests. All proposed additions or modifications to this project will be made to the main EDR_telem.json file. 

To make it easier for people to contribute, we have a python script to convert from JSON to CSV and the other way around. Folks can convert the JSON to CSV, edit the CSV, and convert it back to JSON, OR, contributors could make the changes directly to the JSON file.

>Please note that we validate all additions or proposed modifications before pushing an update. To validate, contributors must include either screenshots of the telemetry or official documentation with the event categories/schema. If you wish to keep the documentation private, please share it with [@kostastsale](https://twitter.com/Kostastsale) or [@ateixei](https://twitter.com/ateixei) to only validate the entries without releasing it to the public.

To ensure a smooth and efficient collaboration process, please follow the guidelines outlined below.


## Reporting Issues

Before reporting an issue, please:

1. Check the existing [issues](https://github.com/tsale/EDR-Telemetry/issues) to see if your issue is already reported.
2. Make sure you are using the latest version of the project.
3. Provide a clear and descriptive title for the issue.
4. Include a detailed description of the issue, including steps to reproduce, expected behavior, and any relevant error messages or screenshots.

## Feature Requests

If you have an idea for a new feature or telemetry enhancement for a specific vendor, please:

1. Check the existing [issues](https://github.com/tsale/EDR-Telemetry/issues) to see if your feature has already been proposed.
2. Provide a clear and descriptive title for your feature request.
3. Describe the feature in detail, including the


## How to make a contribution

The steps below provide an example of contributing to this project: 

### Step 1: Fork the Repository

You'll need to create a fork of the main repository to get started. This will create a copy of the repository under your GitHub account, allowing you to make changes without affecting the main project.

1. Go to the main repository page on GitHub.
2. Click the "Fork" button in the top-right corner of the page.
3. Select your GitHub account as the destination for the fork.

### Step 2: Create a Branch

Before making changes, it's best to create a new branch to work on. This keeps your changes separate from the main branch, allowing for easier organization and tracking of your contributions.

### Step 3: Make Your Changes

Now you're ready to make your additions or modifications to the main EDR_telem.json file. 

- Make your additions or modifications to the file, following the existing structure and format.
- Please populate the events with the below attributes from the **JSON Values** column:

| CSV Values 	| JSON Values               	| Description
|-------	|-----------------------	|-----------------------
| ✅     	| Yes           	        | Implemented
| ❌     	| No       	                | Not Implemented
| ⚠️     	| Partially	                | Partially Implemented
| ❓     	| Pending                	| Pending Response
| 🪵     	| Via EventLogs           	| Via Windows EventLogs
| 🎚️     	| Via EnablingTelemetry         | Additional telemetry that can be enabled easily as part of the EDR product but is not on by default.

Note that the icons are used only when editing the CSV——not the JSON file. The *convert.py* script under *tools* can convert the String values to Icons for better visual representation of the values when converting from JSON to CSV.

### Step 4: Commit Your Changes

After making your changes, you'll need to commit and push them to your forked repository on GitHub.

### Step 5: Create a Pull Request

Finally, you'll need to create a pull request to propose your changes to the main branch and wait for review.

1. Go to the main repository page on GitHub.
2. Click the "Pull Requests" tab.
3. Click the "New Pull Request" button.
4. In the "compare" section, select your forked repository and the branch you created in Step #3.
5. Review your changes and click the "Create Pull Request" button.
6. Provide a detailed description of your changes, provide proof for the proposed changes (from Official docs/Screenshots), and click "Create Pull Request" to submit your proposal.


After submitting your pull request, the project maintainers will review your changes and provide feedback. If your changes are accepted, they will be merged into the main project.

Thank you for your interest in contributing to our project! We appreciate your support!

# Product Documentation References

Below are links to the documentation that we used to populate the comparison table. In cases where the documentation was not clear, we proceeded with lab testing by using methods such as the Atomic Red Team project to retrieve the expected telemetry results.

| EDR Vendor  	| Information                                                                                                                       	|
|-------------	|-----------------------------------------------------------------------------------------------------------------------------------	|
| CrowdStrike 	| Private documentation. Documentation received by contributor.                                                                     	|
| Elastic     	| https://docs.elastic.co/en/integrations/endpoint#logs                                                                             	|
| LimaCharlie 	| https://doc.limacharlie.io/docs/documentation/0b189c00533e5-reference-events                                                      	|
| MDE         	| https://learn.microsoft.com/en-us/microsoft-365/security/defender/advanced-hunting-schema-tables?view=o365-worldwide 	|
| SentinelOne 	| Private documentation. Documentation received by contributor.                                                                     	|
| Sysmon      	| https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon#events                                                            	|
| WatchGuard  	| https://info.cytomicmodel.com/resources/guides/SIEMConnect/en/SIEMCONNECT-EventDescriptionGuide-EN.pdf                                                              	|
| ESET          | https://help.eset.com/ei_rules/1.10/en-US/rule_syntax.html?apicall.html
| Cybereason    | Private documentation. Documentation received by contributor.
| Trellix       | https://developer.manage.trellix.com/mvision/apis/searches (More detailed info on the PR [here](https://github.com/tsale/EDR-Telemetry/pull/5#issuecomment-1515933419))
| Carbon Black  | https://developer.carbonblack.com/reference/carbon-black-cloud/platform/latest/platform-search-fields/
| Cortex XDR    | https://docs-cortex.paloaltonetworks.com/r/Cortex-XDR/Cortex-XDR-Pro-Administrator-Guide/Endpoint-Data-Collection
| HarFang EDR   | Private documentation. Documentation received by contributor.
| Symantec SES  Complete | [EDR event types](https://techdocs.broadcom.com/us/en/symantec-security-software/endpoint-security-and-management/endpoint-security/sescloud/Alerts-and-Events/investigation-page-overview-v134374740-d38e87486/edr-event-detection-types-and-descriptions-v134600024-d38e88380.html), [EDR_Threat_Hunting_Guide](https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/dita/symantec-security-software/endpoint-security-and-management/endpoint-security/generated-pdfs/EDR_Threat_Hunting_Guide.pdf), [Additional event information](https://techdocs.broadcom.com/us/en/symantec-security-software/endpoint-security-and-management/endpoint-security/sescloud/Alerts-and-Events/investigation-page-overview-v134374740-d38e87486/Cloud-Database-Search/filtering-events-v134176814-d38e87340.html#v134176814) 
