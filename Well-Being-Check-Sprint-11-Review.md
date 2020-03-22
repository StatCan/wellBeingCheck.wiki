# Well Being Check Sprint 11 Review
## Present:
Jiandong, Armon, Thierry, Saqib, Ellen, Ali
 
## Notification:
* First version of selection probability (evenly every days)  will be in the release of 23rd march
* Bugs in Notifications Strategy, users been notified overnight and with wrong number,  of notifications this feature not working as specified.
* More testing to be done on different devices and different  simulators (Saqib to provide testing cases by Monday for more testing)
* Notification Simulator has been updated
 
## Dashboard:
* Decimal has been implemented in the summary
* Summary screen has been moved to slider
* Bugs has been fixed
* SQL Query on git for user agent ticket #104
 
## Password:
* Hide/show password has been implemented
* Unexpected behaviour of screen navigation has been fixed
 
## MobileApp-WebAPI-CMP:
* CMP work has been done
* WebAPI work done, it’s working in the cloud UAT Server but couldn’t be deployed to IIS Server (issue related to infrastructure problem, need to be coordinate with IIS hosting team to figure out what’s the problem)
* MobileApp work, a services calls need to be change in the mobile app to consume the modified WebAPI services (Hosted in Wellbeingcheck azure server) 
* SAC code will come from thank you page after the eq submitted. 
 
## Knowledge transfer and documentation need to be completed for the transition of this project:
* Notifications Algorithm
* CMP and WebAPI
* Architecture diagrams
* App support going forward
 
## Key dates:
* Final Well-being Check Mobile Application delivery date : 31 March 2020
* CMP release 1st April (if mobile part of the release)
* Well-being Check WebAPI will be deployed to production server any time when the problems of deployment will be fixed