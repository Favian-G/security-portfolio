# Privilege Audit

## Scope and methodology: 
Live multi-user Azure training tenant | with Reader acces | one PIM-eligible role | Comparing Four different tools; Access Control (IAM) blade, Azure CLI, Azure Resource Graph with KQL, and Privileged Identity Management export.

## Findings & severity-ranked:
**1. Access Control (IAM) blade:** This is where every access adult starts. Under "Check access" is where you can choice to see a specific; user, group, or managed identity and what it holds. Also under this blade is where you can "Download role assignments" which can be formatted as CSV or JSON that includes; RoleAssignmentId, Scope, DisplayName, SignInName, RoleDefinitionName, ObjectId, etc. **Drawbacks:** the report does not include members in the groups | "Identity no found" / deleted accounts will not always be included.  
<img width="1006" height="679" alt="Screenshot 2026-12-01 at 7 14 38 PM" src="https://github.com/user-attachments/assets/755d3ad8-2ec9-4b00-9b99-155dec5e9b33" />

**2. Azure CLI:** Now here is where we can see everything IAM, including members and deleted accounts (a empty principalName). This is Scriptable, meaning that it can be done frequently and effortlessly to ensure that deleted accounts do not still hold permissions. **Drawbacks:** having narrowly scoped permissions can make the look-back call to Microsoft Entra fail, while trying to find the principalName by using the principalID.
<img width="1680" height="883" alt="Screenshot 2026-12-01 at 7 49 09 PM" src="https://github.com/user-attachments/assets/086ea895-f79a-4879-8b79-523bd69410fd" />

**3. Azure Resource Graph with KQL:** Using KQL to query the Azure Resource Manager database is how we can audit the whole tenant. These query are powerful to check for orphaned access and check every subscription for compromised. **Drawbacks:** only active assignments can be seen, not eligibility.
<img width="1680" height="867" alt="Screenshot 2026-12-01 at 9 15 16 PM" src="https://github.com/user-attachments/assets/a388fe41-1fd5-4a59-b4af-7c5357c1dd3f" />
**NOTE:** this query is auditing the whole tenant, if we would want to query a specific orphaned access the following statement can be added after "| extend description = properties.description":

**| where principalId == 'insert orphaned principal ID'**

**4. Privileged Identity Management (PIM) Export:** This is the place to see eligibility vs who currently has elevated privileges. This export also includes when privileges were granted and the reason why. If we go under The Resource audit we are also able to see a complete history of requested, approved, and denied privileges. **Drawbacks:** It will not include any assignments that are not under PIM
<img width="876" height="670" alt="Screenshot 2026-12-01 at 10 11 47 PM" src="https://github.com/user-attachments/assets/b7b49227-068c-4fad-9436-ce0c65e3ba09" />

**5. The Hunt:** Now that we truly understand the different tools that can be used in a Privilege Access Audit, using them in right context is where things get serious.


## Why the orphan matters at all? 

## Recommendations: 

