### Need machine ID to come along with message in order to track which powder levels are being sent from which machine.  
* Most likely a workaround exists on AWS that automatically tracks which machine the levels come from at which point we just do some python calculations before displaying it.

### Displaying powders for machine.  
* Each machine will have 6 different slots for powders and users will manually manage which powders are in which machine by inputting on the website. In the database the powders are simply saved as powders1-6. This solution only works for displaying and will not help with showing older powder levels.  

### A user will have to manually register each machine in the fleet on AWS IoT Core.  
* Needs to be handled manually because this is a new product and isn't using something with already established adding/tracking platform. This also affects how each machine can be sold whether the buyer is able to support and IT help desk or need to rely on a third party.

### Sending signals to check the connection/status of different hardware components of the IoT device.
* Handled in a later sprint. Should have a solution. For MVP, we will simply check if the connection is established and leave it at green if it is connected and red if it is not connected.  

### Receive the message in a properly formatted JSON file that can easily be added straight to the database.  
* Jeffrey assured us that we could send out JSON script and MQTT will send that to AWS IoT core as a JSON object. Therefore we expect to receive A JSON file and the other features that trickle down are built with this assumption.
  
### AWS Cognito is finished. Need a domain name to finish it which we do not have at the moment.
Links for finishing Cognito with domain name:  
[warrant](https://github.com/MetaMetricsInc/django-warrant)  
[different way](https://github.com/labd/django-cognito-jwt)  




