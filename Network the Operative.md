# Tracing the Network of a New Service with only Reader Permissions

## Environment:
Live multi-user Azure training tenant, with Reader access

## THE TICKET: 
Our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?

## THE TRACE: 

**1. The VNet:** I took a look at the Virtual Network thorough the Resource Group that it lives on, and went in to the Subnets blade. In this blade I found the Subnet for the workload, it is using a IPv4 Address with a /24 Subnet mask. I was also able to see that the entire Address Space has a /16 Subnet Mask. 
**Now what does this actually tell us?** This tells us two very important things; where the traffic is originating from for the workload, which is the Private IPv4 Address that we found. Also the /16 tells us how big the VNet is, and the /24 tells us the Subnet size, **with Azure reserving five addresses in it**.

**2. The NSG:** Now I moved to the Network Security Group that the Subnet that we found is in, and took a look at the Inbound Security Rules. 

**Side Bar for a moment:** The Inbound Security Rules are sorted by Priority, 100 - 4096, the lower the number the higher the priority it has, meaning that 100 gets enforced first and processing stops there. Something to note is that Azure has default rules that can not be deleted, these rules deny everything by default and sit at the very end, 65000 and up. 

**OK back to the Trace:** We can see that there is a Inbound Security Rule in place that explicitly allows HTTPS requests via port 443 using TCP, and we can also see the Source IP. Now most importantly the specified priority number, which is set to 310 so it gets explicitly allowed before Azures default rules. taking a look at the Outbound rules there are no custom rules in place. **What exactly does this tell us?** That any traffic from any HHTPS request sent to this workload is coming from the Source IPV4 address that we found.

<img width="1676" height="650" alt="Screenshot 2026-12-18 at 8 24 30 AM" src="https://github.com/user-attachments/assets/7d6ff4de-09a3-4288-ace7-4af29a461bf0" />

**3. The Route:** Taking a look at the Routing Table associated with the Subnet that we found, we can see that there is one entry with a Destination address of 0.0.0.0/0 and the Next Hope Type being a Virtual Appliance. So now things are staring to make sense, this is a classic forced tunnel. Meaning that traffic will be routed straight to the endpoint IP instead of routing to the Virtual Appliance if the destination address is more specific (longer prefix) than the 0.0.0.0/0 address which is the default.

**4. The Private Endpoint:** Lets confirm the the endpoint by

**5. The Name:

## THE ANSWER: 

## WHAT I WOULD FLAG: 
