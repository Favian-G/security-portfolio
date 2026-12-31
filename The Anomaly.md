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
<img width="1674" height="693" alt="Screenshot 2026-12-29 at 8 59 12 PM" src="https://github.com/user-attachments/assets/e0ade4bf-3328-4a62-8704-a986e4777749" />


Now I have the top ten accounts with the most failed logins, with "target-user@madhat.invalid" having 60 failed logins. So let me dive a bit deeper into this account by checking all result of **all sign-in attempts**.
<img width="1663" height="854" alt="Screenshot 2026-12-29 at 9 04 41 PM" src="https://github.com/user-attachments/assets/e686d267-3294-4bbd-a384-ea37a9d158ea" />

That is a **Red Flag**, "ResultType_d" having a value of 0 means that was a successful login.

**What I have currently confirmed:**
- "target-user@madhat.invalid" has 60 failed login attempts.
- "target-user@madhat.invalid" has successfully login.

# The Gap: 
**What could have the attacker reached** with this access is my next question, but before I jump right into that let me take a look at what data is being lodged on the Storage Account. If I go into the Diagnostic settings blade under the storage account I can take a look at every part of the storage account that is being logged.. which is **nothing** in this storage account. Now this is very unusable because this storage account did have logging on before, this means that someone turned it off. 

**Why would someone do this?** Turning off all the logs is like turning off the lights in a room, you wont be able to see anything that is happening in that space. That seems to be the goal of the attack, which is very common for attackers to do (MITRE ATT&CK T1685: Defense Impairment) to avoid any of there new activity to be traced.

**REMARK:** Disabling logging is itself a management operation, so it left logs. Meaning there is a metric log of **when** this happened.

<img width="1663" height="850" alt="Screenshot 2026-12-29 at 10 15 59 PM" src="https://github.com/user-attachments/assets/6fbfc709-ee47-41bf-8ded-5bb979f177db" />


This is not ideal for me and the Security team, our visibility has been delimited; StorageRead, StorageWrite, and StorageDelete logs are no longer being recorded. The team and I can no longer trust the data in the storage account, confidentiality and integrity have both failed.

**Overall I am questioning why was nobody paged?** So I took a look at the condition KQL that determines if a alert is going to be sent out based on explicit threshold of failed login attempts within a hour.
<img width="852" height="427" alt="Screenshot 2026-12-30 at 1 01 52 PM" src="https://github.com/user-attachments/assets/f94c98d9-380d-47b7-9b7b-37e4f934ec6b" />

**How do I know what happened when the lights went dark?** Well data should still be logged on Azure as a backup, but this is only if a Security Analyst / Engineer built a Workbook. So let me take a look if there is a failed sign-ins workbook for backup data and graph visualization. 
<img width="1397" height="493" alt="Screenshot 2026-12-30 at 8 18 17 PM" src="https://github.com/user-attachments/assets/d08444a0-c2fa-47e2-93a2-c2789d5ebaf0" />


Without a doubt the "target-user@madhat.invalid" account is are top priority to take action on. This account brute forced there way in and no alerts were set off.

# Things that I would do to provoke this from happening again:
- **Re-enable logging**, NOTE: this does **NOT** restore any logs that might have been triggered after logs have been turned off. There will be a new log of logging being enabled.
- **Logging should be enforced via a Azure policy** to ensure that all accounts are being compliant, if not the policy will raise a non compliant. This allows Security Analyst to catch and address the resource account right away. (a Deny condition on this policy would restrict this account from even existing if not compliant.)
- **Alerting deletion of a diagnostic setting** is worth having, due to it potentially having a big impact and the likelihood of it happen is very high accounting to MITRE ATT&CK T1685: Defense Impairment.
- **Addressing the threshold of the Condition for the alert.** Right now the Condition that makes the alert go off is relying on a single metric which is WAY TOO HIGH (500 failed sign-ins within a hour) before it goes off. This should be changed to a smaller number which should be tested before deploying to balance false positives and false negatives.
- **Shorting the time of response** Right now the Metric Alert rule is based on traffic within a hour long. Shorting the amount of time a attacker has to guess the credential is efficient to reduce false positives (based on one of the most popular password guessing attacks right now with AI, targeted dictionary attacks).

**For Example:** lets say the threshold is set to 40 within a hour, a attacker can try 39 personalized attacks in a hour, before a alert is set out. In counter, if the time limitation was set to 30 minutes that would give a Security Analyst more time to respond to the start of this attack with still having that threshold of 40 failed sign-ins. 

**NOTE:** Personalize / meaningful passwords are one of the most common things people think about one creating a password, and a attacker with AI can take advantaged of that.

# The Sign-Off:
**The overall posture of your Security is based on your Weakest Measure of Security, and Obscurity is NOT true Security.**

