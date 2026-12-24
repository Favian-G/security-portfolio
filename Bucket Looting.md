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
Lets take a look how this Storage Account can be access. There are Two different ways, the first one is by using Entra ID, or using the Account Key which bypasses Entra and should not be Enabled. In the Developers Storage Account under the Configuration blade we can see that they do have it Disabled, perfect identity is the only way in. Knowing this, we have to check what level privilege these identity hold.   


## THE NETWORK: 

## THE SECRET: 

## THE SECOND COPY: 
