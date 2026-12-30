# Investigating a "Odd behavior" Ticket by Querying a Azure Log Analytics Workspace 

# The Ticket (SOC-1058):
Somewhere in the workspace "law-madhat-lab-chap7" there is a account with odd behavior.

# Environment:
Live multi-user Azure training tenant, with Reader access.

# The Hunt: 
Given that I do not know the Schema of this workspace I need to search all columns in all the tables in the workspace. 
**What do I search?** Well all I know is the ticket number, so lets start by querying "search "SOC-1058". **Now** I see a handoff record the night shift left,
which points me to a custom table (LabSigninLogs_CL), and notes that there was a user account with dozens of failed sign-ins in a single hour from a non-corporate IP.

<img width="1668" height="671" alt="Screenshot 2026-12-29 at 8 36 22 PM" src="https://github.com/user-attachments/assets/2a7288b8-0432-4263-bf9f-c26336c0c9b4" />

**Lets hunt this account down** by querying the LabSigninLogs_CL. I need to filter our query by; failed sign-in attempts, the amount of failed sign-ins, organized in descending order, and only focusing on the top 10 accounts.
<img width="1674" height="693" alt="Screenshot 2026-12-29 at 8 59 12 PM" src="https://github.com/user-attachments/assets/2670d6ff-6c30-40c4-bef2-bac085b1dbe0" />

Now I have the top ten accounts with the most failed logins, with "target-user@madhat.invalid" having 60 failed logins. So let me dive a bit deeper into this account by checking all result of **all sign-in attempts**.
<img width="1663" height="854" alt="Screenshot 2026-12-29 at 9 04 41 PM" src="https://github.com/user-attachments/assets/e686d267-3294-4bbd-a384-ea37a9d158ea" />

That is a **Red Flag**, "ResultType_d" having a value of 0 means that was a successful login.

**What I have currently confirmed:**
- "target-user@madhat.invalid" has 60 failed login attempts.
- "target-user@madhat.invalid" has successfully login.

# The Gap: 
What could have the attacker reached with this access is my next question, but before I jump right into that let me take a look at what data is being lodged on the Storage Account?

# What I Would Do: 


# The Sign-Off: 
