# Tracing the Network of a New Service with only Reader Permissions

## Environment:
Live multi-user Azure training tenant, with Reader access

## THE TICKET: 
Our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?

## THE TRACE: 

**1. The VNet:** I took a look at the Virtual Network thorough the Resource Group that it lives on, and went in to the Subnets blade. In this blade I found the Subnet for the workload, it is using a IPv4 Address with a /24 Subnet mask. I was also able to see that the entire Address Space has a /16 Subnet Mask. 
**Now what does this actually tell us?** This tells us two very important things; where the traffic is originating from for the workload, which is the Private IPv4 Address that we found. Also the /16 tells us how big the VNet is, and the /24 tells us the Subnet size, **with Azure reserving five addresses in it**.

**2. The NSG:** Now I moved to the Network Security Group that the Subnet that we found has, and took a look at the Inbound Security Rules. The Inbound Security Rules are are sorted by a Priority 

**3. The Route:**

**4. The Private Endpoint:**

**5. The Name:

## THE ANSWER: 

## WHAT I WOULD FLAG: 
