In the following AS-IS process for the tenant damage report, there are the following process participants:
* Property Owner
* Tenant
* Property Manager
* Various Maintenance Service Provider

# Input Tenant Damage Report
The process starts as soon as the property manager receives the tenant damage report from the tenant. After receiving the tenant damage report, the property manager's first task is to record and categorize this request manually. As soon as this is done, the property manager prepares a request for offer to various maintenance service partners (1 to many as needed by business rules). Once the maintenance service partners have received the request for offer from the property manager and subsequently submitted an offer, the property manager processes the offers received, classifies them according to the amount and chooses which offer to take for the repair of the broken item.

![Start of As-Is process](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/AS_IS_Process_1.PNG)

# Amount of offers:
Depending on the amount of the incoming offer, the given process takes a certain course, in which different process steps are necessary. 
![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/AS_IS_Process_2.PNG)

![](https://github.com/DigiBP/DigiBP_Cheddar/blob/master/DocuScreenshots/AS_IS_Process_2_1.PNG)

## Amount of initial offer ≤ CHF 1000:
If the offer received is up to CHF 1000, the order is placed. As soon as the order is finished by the maintenance service provider, the property manager get informed by the maintenance service provider who in turn notifies the tenant with a fixed deadline until when the tenants' feedback is due if the repair was successful or not. Afterwards, the maintenance service provider prepares the invoice and hands it over to the property manager. The payment of the invoice is delayed until some feedback is received from the tenant or the set deadline is expired (ca. 2 weeks - not that exact since in the as-is process there is no exact tracking of the damage report cases). During this two weeks the tenant has the possibility to give feedback about the damage repair process and if the original problem could be solved. As a last step, an employee of the property management company either authorizes the payment for the service maintenance provider or in case the problem could not be solved, an incident case is created and escalated to the responsible participants of the process.

## Amount of initial offer > CHF 1000:
If the amount of the initial offer is over CHF 1000, the process takes a different path. If the amount of the initial offer is higher than CHF 1000, the property manager will request a second offer from a different maintenance service provider. Once the property manager has received a second offer, he processes and compares the offers and chooses which offer to accept.

As a next process step there is another process intersection with two alternative process paths. 

## Amount of offer < CHF 5000:
If the amount of the offer is less than CHF 5000, the team leader of the property management company has to make the decision whether the offered goods and services are accepted at the offered price. As soon as the property manager's supervisor has approved the amount of the offer, the order is placed. The property manager is notified by the maintenance service provider as soon as the repair is finished. Then the tenant is going to be notified by the property manager with a specified deadline to give his feedback about the repair and process so far. The maintenance service provider prepares the corresponding invoice and hands it over to the property manager. Having received the invoice from the maintenance service provider, the property manager processes the invoice. The tenant has two weeks the possibility to give a feedback to process. Once the invoice has been processed and the problem has been solved, the property manager authorizes the payment. However, if the invoice was processed by the property manager, but the problem could not be solved, an incident case is created and escalated to the next higher level.

## Amount of offer ≥ CHF 5000:
If the amount is higher than or equal to CHF 5000, the property manager notifies the property owner and informs him about the current situation and the retrieved offers. After the property owner communicates his decision and sometimes wishes how to repair the broken item to the property manager, the property manager processes the decision of the property owner in preparation of the next process tasks. Then the order is placed and the maintenance service provider informed. Once the order is finished, the maintenance service provider notifies the property manager about the status. Subsequently, the tenant is going to be notified by the property manager with a specified deadline to give back feedback if the repair was done properly. The maintenance service provider prepares an invoice and hands it over to the property manager who processes the invoice. Once the invoice has been processed and the problem has been reportet solved by the tenant, the property manager authorizes the payment. However, if the invoice was processed by the property manager, but the problem could not be solved, an incident case is created and escalated to the next higher level.