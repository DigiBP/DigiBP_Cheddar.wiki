In the TO-BE process, the potentials of digitization are now implemented to optimize the existing process and to automate it in certain parts. Subsequently, a brief glance at the TO-BE process, details and a better readable graphics are provided later on in this section.

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/TDR-ToBe-V1-collapsed.png)


## Start of process through Google Assistant:
The process is triggered by the Google Assistant, which is an intelligent digital personal assistant that receives and processes both spoken and typed natural language. In this example natural language is typed for documentation purposes. Multiple questions and follow up questions are used to gather all relevant information from the tenant without having an employee of the property management company being blocked on the telephone or other communications canal.

### Close look on the conversation with Google Assistant
First of all, the Google Assistant asks what type of damage the tenant using the assistant would like to report. In our example, "I have a broken sink and I need a Plumber." is entered as the natural language answer. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleAssistant-Question1.png)

Since the Google Assistant retrieved two information from the first sentence (plumber and broken appliance is the sink) it skips one question about the appliance and directly proceeds with the question how urgent the incident is. Here we just state "very urgent" since not always a proper sentence is necessary to submit to the Google Assistant. This is assumend would also be the case if used by tenants in the real world.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleAssistant-Question2.png)

Next, we are required to estimate the amount of the damage. Here we enter "CHF 500" as the estimated amount of the existing damage. This information is just a rough number so that we can automatically choose the best fitting process variant. However, if the first offer drastically changes the estimation, this value then is used to proceed further with the process - not the estimation of the tenant.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_5.PNG)

After this has happened, we are asked for our home address. After we have entered the address completely, we will be guided to the next step. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_6.PNG)

In the last step, you will be asked for the name of the claimant and afterwards the Google Assistant will submit all the necessary information to process the claim. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_7.PNG)

After the personal assistant has received all the necessary information, it thanks you for reporting the damage online.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleAssistant-Exit-Message.png)

Once the Google Assistant has received all the necessary information, it sends the responses from the claimant via POST request to integromat. With the corresponding scenario a row is written in a GoogleSheet being our fictitious tenant damage database. Several information are stored as well as automatically a Damage-ID-XXXX created and stored in the GoogleSheet. Afterwards, an HTTP request is made and the Camunda process is started with the same information. 

Integromat scenario:
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_1_1.PNG)

GoogleSheet mockup database:
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleSheetDatabase/GoogleSheet-Database.png)

## First automatic process tasks
In the first section of the newly digitized process the tasks are automated in a way, that for most cases (small amount of damage value according to the decision table) the request for proposal is sent automatically to the prioritized maintenance service provider per category. This is quite a profound change to the as-is manual process currently used. Ideally, the green marked section is executed automatically and the first user task is then to process the retrieved proposal since we can not guarantee that there is no media break from the outside provider offering the repair to us.
If the amount exceeds the values per category from the decision table the request for proposal (RFP) is prepared manually since the damage value is considered high and the specific order of proposals should be definied by a human before requesting the repair offer. Nevertheless, also here the messaging is afterwards automated by the process environment.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/First-Section-ToBe.png)

The referenced decision table: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/Category_Decision-Table.png)

## XOR-Gate to get on the track of the appropriate offer approval process tasks
The following section of the tenant damage report process offers 3 distinct process path that are automatically decided upon by the amount of the first received offer. All offers up to CHF 1000 are approved automatically and no further user task is required - the green arrows path. However, for all the other "high damage value" cases several user tasks are needed to first, request second offers from different maintenance service providers and then approve it either internally with the account manager or externally with the property owner. These process flows are distinguished by the color of the arrows (orange for the internal approval / red for the property owner approval).

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/Middle-Section-Offer-Approval-Process.png)


## XOR-Gate to get on the track of ordering or preparing an incident case
The third section of the tenant damage report process handles the ordering of the repair as well as receiving the invoice and paying the invoice. 
Firstly, if the proposal could not be accepted - due to any reason and following the process tasks before - obviously the ordering tasks etc. are skipped (red arrows). It is inherited, that without ordering any repair, the problem is not solved, therefore an incident case needs to be prepared. Reasoning for the incident case is that individual measures need to be taken for every further step. So all the information needs to be prepared and then the case is handled outside of the standardized, automated and digitized process.

The green arrows process flow deals with ordering the offer and paying the invoice as well as corresponding with the tenant to have a basic quality assurance in place. The first service tasks place order stores the details about the order (timestamp, value of order) to the according data set inside of the GoogleSheet database. Then the order is sent to the maintenance service provider to conduct the actual repair.
As soon as the repair is finished (all the handling of setting up an appointment with the tenant etc. is handled by the maintenance service provider itself) the property management company gets notified. Upon notification of the finished repair, a message gets sent to the tenant asking if the repair is done in such a manner that the initial problem is now solved and if there are any additional comments on handling the repair of the damage.
Now, the tasks are parallelized since we have no control over when the feedback and/or the invoice are incoming. For the invoice, as soon as it gets received it needs manual inspection at the user task process invoice. If the invoice is correct and accepted the following up service tasks is storing the timestamp and amount of invoice to the according dataset inside the GoogleSheet database. 
The second path of the parallelized flow waits for the tenant feedback if the repair was successful. If there is any feedback within the stated 14-days waiting period, the information is processed through a user task. If there is no feedback within 2 weeks the process automatically assumes that no feedback is positive feedback and therefore completes the task assume problem solved. If there is no negative feedback from the tenant, the user task authorize payment deals with the actual approval of the financial transaction.

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/Ending-Section-PlaceOrderGetFeedback-Pay.png)

## Highlight of external process property owner (ProcessID "PropertyOwnerDecision")
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/external-property-owner-decision.png)

In the external process where the property owner makes up his decision we implemented a simulation of the property owner decision via script task. We used the script lines: 
> accept = Math.random() >= 0.25; 
execution.setVariable("ProposalAccepted", accept);
execution.setVariable("DataTransmissionPO", true);

To  set the Variable ProposalAccepted to true or false based on a probability of 75% true to 25% false. So in 3/4 of the cases the property owner would accept our proposal to proceed with the repair offer he got from the property management company. This is done intentionally on the assumption, that the property owner is more likely to accept the proposal since the property management already prepared everything - the owner needs just to approve it. 

Additionally, the sent back message via the intermediate message throw task also sets 2 variables of the main process via the following expression: 
> ${execution.getProcessEngineServices().getRuntimeService().createMessageCorrelation("Inbound-PODRDecisionNew").setVariable("DataTransmissionPO", DataTransmissionPO).setVariable("ProposalAccepted", ProposalAccepted).correlateWithResult()}


## Description of service task place order
The service task place order consists of the http-connector sending a HTTP Post request with the relevant payload. This request is sent to the according integromat scenario "DIGIBP - OrderConfirmation". The scenario receives the HTTP request first, then it searches in the GoogleSheet for the right DamageID and then updates this row in column I and K with the timestamp when the order got placed and the confirmed damage value. 

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/Integromat-OrderConfirmation.png)

## Description of service task add billed amount
This service task makes a similar update to the GoogleSheet as the previously described service task. Except for this time, the updated columns are exchanged to the columns L and M and are filled in with the corresponding information of the timestamp when the bill was processed and how high the billed amount was.

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/Integromat-AddBilledAmount.png)
