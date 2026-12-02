# PIM / IAM Privilege Audit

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
**The scenario:** I have been tasked to find and adult an account that holds over-provisioned access on a hidden resource group. 

I began by checking My roles to see if I had elevated privileges for this resources group under the Azure resources blade in PIM. I found that I did not, but that I was eligible so I request privileges.
<img width="1676" height="709" alt="Screenshot 2026-12-02 at 11 40 47 AM" src="https://github.com/user-attachments/assets/f82ab5c8-3a3e-4525-b343-b36efa4b5ccf" />

After being granted elevated privileges, I investigated the resource group "rg-madhatlabs-hidden-pim". Under the IAM blade I was able to "Download role assignments", in a JSON format. While going through the JASON file I was able to see many different RoleDefinitionName such as; Defender for Storage Scanner Operator, Log Analytics Contributor, Managed Identity Operator, and "Owner", which Caught my attention. Taken a look at Condition is where we can see the permissions this account holds which are; Microsoft.Authorization/roleAssignments/write and Microsoft.Authorization/roleAssignments/delete, this account can manipulate roleAssignments by writing or/and deleting them.
<img width="1666" height="755" alt="Screenshot 2026-12-02 at 12 00 56 PM" src="https://github.com/user-attachments/assets/b1348118-681e-4eaf-9cc2-d0eed8b07d7d" />

| **Method**                     | **Sees**                                                                  | **Misses**                          |
|--------------------------------|---------------------------------------------------------------------------|-------------------------------------|
| IAM Blade / Assignment Export  | Active assignments at scope & inherited                                   | Members, "Identity no found"        |
| Azure CLI                      | Same as IAM Blade + "Identity no found" (empty principalName / Orphans)   | One scope per run                   |
| Resource Graph (KQL)           | Whole tenant in one query, Orphans                                        | Eligibility                         |
| PIM export                     | Eligible vs active, activation history                                    | Assignments not under PIM           |

## Why the orphan matters at all? 
Orphan accounts are a ticking time bomb, they have permissions (e.g write, delete) and no legit owner. These accounts can be the reason why a organization has hidden resource groups in their tenant. They are accounts that adversary can jump onto and claim it as theirs with the current permissions that have been living on them. 

For example: Lets say there is a organization that had a contractor that needed elevated permissions permanently for a project, and now that the contractor has finished his project and the account has been deleted. 
- His account being deleted only means a empty principalName, the privileged permissions are still living.
- Now lets say a employee at the organization fell for a phishing attack and they steal that employees credentials and MFA section token.
- The adversary now has access to this employees account, but this employee has limited permissions.
- So now within just a few minutes of reconnaissance the adversary finds the contractors Orphan account, which is highly privileged and claims it as their own.
- Well, the adversary now can do everything that the contractor could do with his privileged account.

## Recommendations: 
My final recommendations are to have all assignments under PIM to ensure privileged access is requested | have a script ready that query the whole Tenant (**ONLY** if all assignments are under PIM) | have recurring PIM / IAM Audits | start ensuring that permissions are revoked when deleting accounts | ensure that Orphan accounts are taken care of properly if any exist.
