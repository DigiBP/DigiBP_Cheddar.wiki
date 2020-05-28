
## Additional analytics scenarios based on actively captured attributes
### Specific execution times spanning over multiple tasks
Further process insights can be evaluated more precisely and adequate with the proper set up of additional retrieved information about each process execution in the database. 
As a simulated database we used a google sheet for demonstration purposes. Every process execution started via conversational AI stores some initialization information into the google sheet. 
There we record additional information about process execution times not per task but per execution. The following timestamps are considered: 
-	Reporting Datetime of the damage report
-	Order placed Datetime of the damage report
-	Invoice received Datetime of the damage report

Example - please note that we have only date-entries where we actually placed an order. The absence of any information in these specific columns mean that we finished the process without placing an order (offer was not satisfying for example): 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleSheetDatabase/GoogleSheetEntries-timestamps.png)

With this additional information we can precisely and adequately analyze how time consuming our process is from the initial report to the order placement of an external maintenance service provider. This is a more generalized timespan that we can optimize and that has a perceived impact on the overall process execution performance also for the tenant itself. 

With order placed to invoice received we can analyze – in combination with the requested service provider – how its general availability is and how fast our partners are in performing the maintenance tasks and closing the cases. The case closed for the maintenance partner is considered at the moment we receive the invoice. This information also provides leverage for bargaining with our maintenance partners and helps our tenants as well as property owners be helped more efficiently. 

### Proposed to billed amount comparison
A second additional process measure considers the deviations of the named prices on proposals compared to the received invoices. There we have two calls for action: If we constantly receive higher invoices than the proposals from varying maintenance providers, we need to adjust the information given to request the proposals to enhance the overall accuracy of the proposals received. 
If we see that in general, all the invoices match the proposed amounts but for one or two partners, we can then specifically ask them and negotiate for better order handling. This again enhances the efficiency and effectiveness of the handling of the tenant damage reports for our property owners and tenants.

Example: 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/GoogleSheetDatabase/GoogleSheetEntries-amounts.png)