In the TO-BE process, the potentials of digitization are now implemented to optimize the existing process and to automate it in certain parts. Subsequently, a brief glance at the TO-BE process, details and a better readable graphics are provided later on in this section.

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/ToBe/TDR-ToBe-V1-collapsed.png)


## Start of process through Google Assistant:
The process is triggered by the Google Assistant, which is an intelligent digital personal assistant that receives and processes both spoken and typed natural language. In this example natural language is typed for documentation purposes. Multiple questions and follow up questions are used to gather all relevant information from the tenant without having an employee of the property management company being blocked on the telephone or other communications canal.

### Close look on the conversation with Google Assistant
First of all, the Google Assistant asks what type of damage the tenant using the assistant would like to report. In our example, "electrician" is entered as the keyword. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleAssistant-Question1.PNG)

Now we are asked by the Google Assistant what type of applicator is broken. Here we enter "light" as a keyword.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_3.PNG)

In the next step of the process, we inform the Google Assistant that our existing case is urgent.
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_4.PNG)

Next, we are required to assess the amount of the damage. Here we enter "CHF 500" as the estimated amount of the existing damage. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_5.PNG)

After this has happened, we are asked for our home address. After we have entered the address completely, we will be guided to the next step. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_6.PNG)

In the last step, you will be asked for the name of the claimant and afterwards the Google Assistant will collect all the necessary information to process the claim. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_7.PNG)

After the personal assistant has received all the necessary information, it thanks you for reporting the damage via online. In addition, the question from the assistant as well as the corresponding answers from the damage report appear as an overview. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_7_1.PNG)

Once the Google Assistant has received all the necessary information, it sends the responses from the claimant to the Webhooks. Then a row is written in GoogleSheets and a Damage ID, i.e. Damage-ID-29 is created. Afterwards, an HTTP request is made and the Camunda is started. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_1_1.PNG)

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/TO_BE_Process_8.PNG)

