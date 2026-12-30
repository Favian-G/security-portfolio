# Investigating a "Odd behavior" Ticket by Querying a Azure Log Analytics Workspace 

# The Ticket (SOC-1058):
Somewhere in the workspace "law-madhat-lab-chap7" there is a account with odd behavior.

# Environment:
Live multi-user Azure training tenant, with Reader access.

# The Hunt: 
How you oriented: Given that we do not know the Schema of this workspace we need to search all columns in all the tables in the workspace. 
**What do we search?** Well all we know is the ticket number, so lets start by querying "search "SOC-1058". **Now** we can see a handoff record the night shift left,
which points me to a table I would have not thought about checking before.
<img width="1658" height="521" alt="Screenshot 2026-12-29 at 7 22 06 PM" src="https://github.com/user-attachments/assets/7bb12c55-e2c9-4127-a488-e4ce62c7b140" />


# The Gap: 


# What I Would Do: 


# The Sign-Off: 
