## Access to and preparation of the application event logs

First the access to the raw event logs from Camunda needs to be set up and then the corresponding JSON-File needs to be retrieved and stored. 
For our group Cheddar the access to the full history log is provided under the following link: 
https://digibp-cheddar.herokuapp.com/rest/history/activity-instance

The download and storage of the JSON file is straight forward with Firefox browser. The following is the access site to the camunda activity history log: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/JSON-RAW.png)

Afterwards, we converted the retrieved activity log with an online JSON (to XLSX) to CSV converter that resulted in a raw csv activity log file. The cleaning of the file focused only on the processDefinitionKey "TDR-ToBe-V1" as our main processes. Also not that only completed process instances are available in the history log and now running processes are included in the data set. All the external processes that are involved in this process model are not included into the process mining scenario as well since these are out of our direct influence to take optimization actions if we discover optimization potential with our process mining approach. 

The following columns were deleted from the original json-file-data in order to eliminate unnecessary data pooling: 
-	parentActivityInstanceId
-	activityId
-	processDefinitionId
-	executionId
-	taskId
-	calledProcessInstanceId
-	calledCaseInstanceId
-	tenantId
-	removalTime
-	rootProcessInstanceId

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/CSV-Columns-toClean.png)

This left us with the condensed activity history containing only the relevant columns for analysis: 
-	id
-	activityName
-	activityType
-	processDefinitionKey
-	processInstanceId
-	assignee
-	startTime
-	endTime
-	durationInMillis
-	canceled
-	completeScope

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/CSV-cleaned.png)

This data structure with the remaining activity log data was then imported into ProM 6.9 to first map it into a XES file that then could be analyzed with the software. 

First step of import: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/ProM-Config1.png)
Second step of import: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/ProM-Config1.png)

This left us with an overview over the total traces in the log. Please note that there are only 10 traces documented which were just test-process-executions anyway. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/LogOverview.png)


## Analytics Scenarios from retrieved application event logs
The following analytics scenarios are defined to analyze process performance with the retrieved activity log information: 
-	Duration of each manual Task to identify the most time-consuming tasks for optimization activities according to the pareto principle
-	Workload distribution among the various assignees
-	We identify three main process patterns: Small tenant damage – highly automated / Medium tenant damage – decision on improvement made in-house / large tenant damage – decision on improvement made externally. Therefore, we can analyze each of the three typical process flows if they were followed exactly (by count of typical number of executed tasks and deviation)
-	Additionally, we analyze the distribution of the cases according to the activity logs (how many followed the small tenant damage / medium tenant damage pattern /large tenant damage pattern)

Please note that this was just an exploration of possibilities rather than an extensive process mining approach to introduce radical new findings to redesign the process from scratch.

For an overview, a visualization is made which process task is followed by which task and how many traces per "lane" was documented in the log: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ProcessMining/ProcMining.png)

## Conclusion
This was just a quick glance on what could be extracted from the process history activity log and what to expect and what's not easily reachable. Of course, for an analysis with a good foundation many process traces would be needed and also from a productive environment not only based on test-process-executions. Nevertheless it offers good insights without having too much to worry about what to capture and what not since Camunda captures this data automatically in the background.