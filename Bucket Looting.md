# Tracing a Azure Data-Access Chain End To End

## Environment:
Live multi-user Azure training tenant, with Reader access and Key Vault Secrets User role. 

## Scenario: 
A developer want to know how their application reaches the customer data. Their application reads a database connection string from Key Vault at startup, but they've never traced what is actually on the other end of that secret.

## THE DATA of the Storage account: 
Every Azure blob on a Storage Account has its own name. Knowing that, we should know what its name is because it shows up in; connection strings, in DNS logs, and in the applications own configuration. We can find that name by going into the Storage Account through the Resource Group that it live in, and looking under "primaryEndpoints" on the JSON view of the Overview blade. On this JSON view of the Overview blade we can also see what Type of Storage Account this is (StorageV2).
<img width="1674" height="906" alt="Screenshot 2026-12-23 at 6 48 57 PM" src="https://github.com/user-attachments/assets/b3efc3e8-39be-45de-abc2-d42b7073c6bb" />

**Now** we should take a look at what type of Redundancy is in place under the "Redundancy" Blade. In here we can see that this Storage Account is running Geo-zone-redundant storage (GZRS), which is a great choice to ensure the application does not go offline even in the case of a Natural Disaster occurring. We can also take a look at where the Data Centers are located, which one is the Primary one, and if they are currently available. NOTE: this is where the Data actually lives, a data center in the Central US with three extra copies across three different zones in that region, plus three more copies in the Secondary region.
<img width="1274" height="521" alt="Screenshot 2026-12-23 at 7 28 59 PM" src="https://github.com/user-attachments/assets/3f1c16a9-ca14-428e-80f7-4bc57545d4ba" />

## THE KEY POSTURE:
Lets take a look how this Storage Account can be access. There are Two different ways, the first one is by using Entra ID, or using the Account Key which bypasses Entra and should NOT be Enabled. In the Developers Storage Account under the Configuration blade we can see that they do have it Disabled, perfect identity is the only way in. 
<img width="783" height="612" alt="Screenshot 2026-12-24 at 11 53 33 AM" src="https://github.com/user-attachments/assets/774dc6be-bfab-465c-843e-e17d3160eb2f" />

**Knowing this**, we have to check what level of privilege these identities hold. So we Check Access inside of the Access Control (IAM) blade, in here we can see the User-assigned managed identities and if we go into the applications identity we can see what roles it holds. Which in our case is a built in role with read/write permissions on the blob container.
<img width="1680" height="610" alt="Screenshot 2026-12-24 at 12 04 37 PM" src="https://github.com/user-attachments/assets/50199dc2-9cc3-46f3-89fa-5fa565a2585c" />

<img width="1452" height="616" alt="Screenshot 2026-12-24 at 12 12 14 PM" src="https://github.com/user-attachments/assets/f645f491-747c-4bf1-936a-b82cf40ca4e0" />

## THE NETWORK: 
Let us now trace how the applications traffic reaches the Storage Accounts data. We can start this trace by going into the Networking blade on the Storage Account and checking if Public network access is Disabled or Enabled, in our case it is Disabled. Perfect. Now we know that the only other way to reach the storage account is through a private endpoint. If we navigate to the Private endpoint side of this blade we can see the endpoint that reaches the storage account via a Private data Link. **The trace is lining up**, Data from the Application is forwarded to the Private Endpoints IPv4 address and from there it reaches the Storage Account via a Private Data Link.
<img width="1216" height="434" alt="Screenshot 2026-12-24 at 1 41 05 PM" src="https://github.com/user-attachments/assets/054c1882-e94b-4d43-bcc0-58546cc7be93" />

## THE SECRET
**Remark:** The Application does NOT Authenticate using a Account Key, because as we seen before it has "Allow storage account key access" Disabled. Perfect.

We can take a look at the Key Vault that lives inside of the same Resources Group as the storage account. Inside of this Key Vault is where the Storage Account's Secrets live. This is also where the Application comes to Authenticate as a **Managed Identity**. 
**How does the app get its connection string at runtime?** It calls to the Key Vault and Authenticates using its Managed Identity to receive the connection string.

## THE SECOND COPY: 
**Taken a deeper look**, I noticed that there was a second Storage Account in the same Resource Group as the Applications storage account, the name worries me "stmadhatlabbackup". The developer never mentioned a Backup Account for the Applications Storage Account, so let me take a look at it. This backup Storage Account is located in the same region as the primary account (Central Us) which tells us that this is not the redundant Storage Account that we have in East US 2. Let us take a look at **How** its accessible by going into the Networking blade and seeing if "Public network access" is Disabled, which is NOT... THIS IS BAD. This means that anyone on the internet can Access this Storage Account using its URL. Now I am questioning how is this Storage Account Authenticating, is it Authenticating using a Account key or a Managed Identity? We can find out under the Configuration blade, "Allow storage account key access" should be Disabled, and it is NOT... this is BAD. This means that if the Account key gets leaked the entire Storage account is venerable because it bypasses identity. We can also see that "Allow Blob anonymous access" is Enabled... this is BAD. This being enabled means that containers inside the storage account can be configured for public read access... not ideal at all.

<img width="1118" height="521" alt="Screenshot 2026-12-24 at 3 44 17 PM" src="https://github.com/user-attachments/assets/7e27d48a-99c5-446d-9ab0-755c6ad122db" />
<img width="1173" height="603" alt="Screenshot 2026-12-24 at 3 10 35 PM" src="https://github.com/user-attachments/assets/e1d42217-ad42-433f-baa1-b224a1a6290b" />

## Key Take away:
**This Backup Storage Account CRUSHES** all the excellent security measures that were in place on the original Storage account (madhatlabchap6). **An attacker does not chase or prioritizes the hardest to get into Resource, the Backup is wide open to the internet with all the privileges a attack would love and with the same data that they desire.** 

**Why do these things happen?** Someone wanted copies of data quickly, the secure way to do it was too slow and inconvenient for them so they made a throwaway copy. 

**The recursing problem:** These "Throw Away" copies out live the task that it was used for. The person never gets to properly delete these copies, so they stay living on the Resource Group.

**The reality:** This happens all the time, a temporary configuration gets forgotten about or overlooked. This is one of the most common causes of cloud data exposures, not something that should be done, **its something that all Analysis should be aware of.**

<img width="925" height="338" alt="Screenshot 2026-12-25 at 12 17 43 AM" src="https://github.com/user-attachments/assets/8e6d61f1-94f7-422d-851f-6dbe0746742f" />


