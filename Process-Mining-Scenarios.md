## Access to and preparation of the application event logs

First the access to the raw event logs from Camunda needs to be set up and then the corresponding JSON-File needs to be retrieved and stored. 
For our group Cheddar the access to the full history log is provided under the following link: 
https://digibp-cheddar.herokuapp.com/rest/history/activity-instance

The download and storage of the JSON file is straight forward with Firefox browser. Afterwards, we converted the retrieved activity log with an online JSON (to XLSX) to CSV converter that resulted in a raw csv activity log file. The cleaning of the file focused only on the processDefinitionKey "TDR-ToBe-V1" as our main processes. All the external processes that are involved in this process model are not included into the process mining scenario since these are out of our direct influence to take optimization actions if we discover optimization potential with our process mining approach. 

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

This data structure with the remaining activity log data was then imported into ProM 6.9 to first map it into a XES file that then could be analyzed with the software. 

## Analytics Scenarios from retrieved application event logs
The following analytics scenarios are defined to analyze process performance with the retrieved activity log information: 
-	Duration of each manual Task to identify the most time-consuming tasks for optimization activities according to the pareto principle
-	Workload distribution among the various assignees
-	We identify three main process patterns: Small tenant damage – highly automated / Medium tenant damage – decision on improvement made in-house / large tenant damage – decision on improvement made externally. Therefore, we can analyze each of the three typical process flows if they were followed exactly (by count of typical number of executed tasks and deviation)
-	Additionally, we analyze the distribution of the cases according to the activity logs (how many followed the small tenant damage / medium tenant damage pattern /large tenant damage pattern)

## Additional analytics scenarios based on actively captured attributes
### Specific execution times spanning over multiple tasks
Further process insights can be evaluated more precisely and adequate with the proper set up of additional retrieved information about each process execution in the database. 
As a simulated database we used a google sheet for demonstration purposes. Every process execution started via conversational AI stores some initialization information into the google sheet. 
There we record additional information about process execution times not per task but per execution. The following timestamps are considered: 
-	Reporting Datetime of the damage report
-	Order placed Datetime of the damage report
-	Invoice received Datetime of the damage report

With this additional information we can precisely and adequately analyze how time consuming our process is from the initial report to the order placement of an external maintenance service provider. This is a more generalized timespan that we can optimize and that has a perceived impact on the overall process execution performance also for the tenant itself. 

With order placed to invoice received we can analyze – in combination with the requested service provider – how its general availability is and how fast our partners are in performing the maintenance tasks and closing the cases. The case closed for the maintenance partner is considered at the moment we receive the invoice. This information also provides leverage for bargaining with our maintenance partners and helps our tenants as well as property owners be helped more efficiently. 

### Proposed to billed amount comparison
A second additional process measure considers the deviations of the named prices on proposals compared to the received invoices. There we have two calls for action: If we constantly receive higher invoices than the proposals from varying maintenance providers, we need to adjust the information given to request the proposals to enhance the overall accuracy of the proposals received. 
If we see that in general, all the invoices match the proposed amounts but for one or two partners, we can then specifically ask them and negotiate for better order handling. This again enhances the efficiency and effectiveness of the handling of the tenant damage reports for our property owners and tenants.