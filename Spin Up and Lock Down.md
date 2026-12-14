# Pre-production Deploy Review On a Intern Function App

## Environment / Scope:
Live multi-user Azure training tenant, with Reader access

## Context: 
An intern deployed a function service named "func-intern-notify" on Friday at 4:57pm, which goes against standard practice. Now its Monday and I have been ticketed to review the service before it ships to production. 

## Method:
I was not provided any written standards so I will be reviewing the service against existing healthy production services in the shared production resource group. While reviewing the service I will be asking myself **5 questions** that will set the route of the review:

Where is it?  |  Who is it?  |  Where does its data go?  |  Who can reach it?  |  And what do we fix first?

## Findings:

**1. The Where:**
The function service "func-inter-notify" is in the resource group named "rg-madhat-lab-chap4". The intern deployed this function service in the region "Australia East", this is not a good thing to see because this service crosses region boundaries. Which means that every ingress (call to the service) has unnecessary latency and egress (every call back) now is accumulating unnecessary costs.

**Lesson for the Intern:** Ensure that you are checking what region you are deploying your services, because you are currently adding unnecessary latency and cost to the Azure service. The Production service region should be: "Central US".
<img width="1676" height="777" alt="Screenshot 2026-12-12 at 12 03 19 PM" src="https://github.com/user-attachments/assets/e4babe24-0037-4fad-a259-2edfd4b38a59" />


**2. The who:**
Moving onto how this function app authenticates to its dependent; System Assigned, User Assigned, or a Stored Secret? Under "func-inter-notify" identity blade, we can see that System Assigned is off and User Assigned is empty. Meaning that its authenticating with a Secret, something that we only want to do when there is no other choice. Now if I compare this to a healthy function service in production we can see a clear difference, the healthy service is using a User Assigned Identity named "id-madhat-shared", vs a Stored Secret.

**Lesson for the Intern:** Authentication for production should be authorized by using a User Assigned Identity which is named "id-madhat-shared". Note: try to always use a System Assigned or a User Assigned Identity for Authentication rather then a Stored Secret.
<img width="1680" height="746" alt="Screenshot 2026-12-12 at 12 31 41 PM" src="https://github.com/user-attachments/assets/d2b1e070-185e-4da6-ad5e-30fe551a640a" />

**3. Where data is going:** Under the same resource group there is a Storage account named "stinternnotify24954", and this is where the Intern is storing the Identity Secret. Note: This storage account is also located in the region "Australia East". Now if we go into the storage account and investigate the containers blade, we can see 5 different containers with one standing out with Anonymous Access Levels being set to Blob instead of Private. If we go into the container we can see a file names "deploy-notes.txt", that holds a URL to this file that has no password, token, etc in place to restrict unauthorized access. So this file is out in the internet for anyone to see with the URL, and if we dive into the context of the file we can see that the intern almost stored the Secret in here. 

**Lesson for the Intern:** Make sure to know who has access to your files and how you are storing information. Your URL is accessible to anyone on the internet.
<img width="1677" height="849" alt="Screenshot 2026-12-12 at 1 44 51 PM" src="https://github.com/user-attachments/assets/cec831c0-aeae-4d26-b0c5-1813661971f8" />

**4. Who can reach it:** The interns Function App should not have any open doors, after all this is a function app so IF [Specific thing happens] THEN [Do the following]. Meaning we need to make sure there are proper Access Restrictions in place to close any open doors. Under the networking blade of the function app we can navigate to "Enabled with access restrictions" to see all Access Restrictions in place. **For the Interns function app the current Access Restrictions are in Place:**
<img width="1140" height="383" alt="Screenshot 2026-12-12 at 1 57 51 PM" src="https://github.com/user-attachments/assets/93468fb1-b099-4cd2-b6e2-5879ad04988d" />
- As you can see above there are zero Access Restrictions in place, access is set to Name = "Allow all" | Source = "Any" | Unmatched rule action = Allow

In contrast, Production Function apps have Access Restrictions to close any doors and have Unmatched rule action = Deny to ensure zero trust in this network.
<img width="1140" height="383" alt="Screenshot 2026-12-12 at 1 57 51 PM" src="https://github.com/user-attachments/assets/7d608b6b-8f36-467a-9c0a-82f877262f8a" />

**5. What do we fix first:** The "Intern-notes" Container needs to be remove immediately. This container has a public facing file that is accessible to anyone with the URL. The file contains a portion of the secret which can be used to attack the Function app.

## The Priority Call:

| Priority:           | Why:                                                                                          |
|------------------------------|--------------------------------------------------------------------------------------|
|First: "Intern-notes" Container | Should be Deleted, this container holds a .txt file that contains part of the Secret |
|Second: Replace the Secret    | The Function app should authenticate using a User Assigned identity, to avoid credential leaks |
|Third: Region                 | Region for the Interns Function app and Storage Account need to be updated to Central US to avoid unnecessary cost |
|Forth: Access Restrictions    | There should be a baseline deny rule, also "Unmatched rule action" should be deny to ensure all doors are closed |            |

## Recommendations:
- Go through this Check List before deploying a Resource:

- [ ] Identities should be stored as User Assigned or System Assigned.
- [ ] Check the Region for the deployment.
- [ ] Ensure Access Restrictions are configured aligned with the specific Resource and Resource Group standards. 
