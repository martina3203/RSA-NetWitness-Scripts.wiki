# Uglyrules.py
This script is meant to help identify rules that have common characteristics that may identify  


## The technical summary of what I am doing in the script.
The python script calls the mongoexport cli and performs an export of the rule and synchronization collections on the sa database. We query synchronization itself because that tells us which rules are deployed and correlate that to the rules stored in the rule collection.