This script is meant to help identify rules that have common characteristics that may identify a rule that may not be optimized that the user can review.

***

### The Technical Summary
The python script calls the mongoexport cli and performs an export of the rule and synchronization collections on the sa database. We query synchronization itself because that tells us which rules are deployed and correlate that to the rules stored in the rule collection. I return this information from mongoexport as a json array.

For each deployment, I review each rule and look for attributes about it that may indicate a performance problem. I am primarily looking for CPU intensive operations as this is usually the problem with cases like this. If it's ESA_ADVANCED rule, I can review raw EPL and look for substrings in it such as "LIKE" statements and alert the user to verify they are needed. If it's an ESA_BASIC rule (means constructed with the Rule Builder) I examine the JSON elements for the meta key being used as well as the operations performed with it. I alert on items like ignoreCase so that user can review and make sure this is needed in this location.

Presently, all of my attributes and comments are routed to standard out in this release. If the user the needs to capture this to a file, they can use the > operation on the command line.

***

### Accepted Parameters
