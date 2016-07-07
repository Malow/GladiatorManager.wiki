Add 10 chars randomly to accounts when created.  
MercenaryRequest.setInitialMercenaries with String charIds[5], String email and String authToken parameter  
Deletes the other 5 characters not chosen from the account and sets account state to 100.  
Joins a division with the team.  
Return account-state on login/register/resetpw, or add a new /getaccountstate so clients can know what to do.  

Decide to stick to CRUD (causing "SetX" to require read -> update") or to stick with specific SetX methods and update all existing ones to correspond.


-

A threaded logger class to replace all syso's that supports multiple log levels, files and multiple threads accessing it. Helps debugging and prevents the disk from being the bottleneck when sysoing on nohupped linux.

End-to-End test client that tests functionality via HTTPS-api.

Admin GUI client and special Admin GUI API that it uses.

In-memory storing of common data (like account_id -> email).

Multithreaded execution, having multiple threads handle requests and making everything threadsafe.