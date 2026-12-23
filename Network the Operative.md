# Tracing the Network of a New Service with only Reader Permissions

## Environment:
Live multi-user Azure training tenant, with Reader access

## THE TICKET: 
Our new Azure service can reach the customer data storage account, but I don't understand why or how. Can someone walk me through the network path?

## THE TRACE: 

**1. The VNet:** I took a look at the Virtual Network thorough the Resource Group that it lives on, and went in to the Subnets blade. In this blade I found the Subnet for the workload, it is using a IPv4 Address with a /24 Subnet mask. I was also able to see that the entire Address Space has a /16 Subnet Mask. 
**Now what does this actually tell us?** This tells us two very important things; where the traffic is originating from for the workload, which is the Private IPv4 Address that we found. Also the /16 tells us how big the VNet is, and the /24 tells us the Subnet size, **with Azure reserving five addresses in it**.

**2. The NSG:** Now I moved to the Network Security Group that the Subnet that we found is in, and took a look at the Inbound and Outbound Security Rules. 

**Side Bar for a moment:** The Security Rules are sorted by Priority, 100 - 4096, the lower the number the higher the priority it has, meaning that 100 gets enforced first and processing stops there. Something to note is that Azure has default rules that can not be deleted, these rules sit at the very end, and denying all remaining inbound traffic (65000 and up).

**Ok back to the Trace:** On the Inbound side, we can see that there is a Security Rule in place (allow-vpn-https at priority 310) that explicitly allows HTTPS requests via port 443 using TCP from the specific Source IP before Azure's default deny rules. However, that inbound rule only covers traffic coming into the workload, because the workload is initiating the connection to the storage account so Azure checks the Outbound rules instead. Taking a look at the Outbound rules, there are no custom rules in place. **What exactly does this tell us?** That the workload's connection to storage is permitted out, and the return traffic is automatically allowed back in because NSGs are stateful.

<img width="1676" height="650" alt="Screenshot 2026-12-18 at 8 24 30 AM" src="https://github.com/user-attachments/assets/7d6ff4de-09a3-4288-ace7-4af29a461bf0" />

**3. The Route:** Taking a look at the Routing Table associated with the Subnet that we found, we can see that there is one entry with a Destination address of 0.0.0.0/0 and the Next Hop Type being a Virtual Appliance. So now things are staring to make sense, this is a classic forced tunnel. **Meaning** that traffic will be routed straight to the endpoint IP instead of routing to the Virtual Appliance if the destination address is more specific (longer prefix) than the 0.0.0.0/0 address which is the default.

**4. The Private Endpoint:** Lets confirm the endpoint, we can do this by going into the private endpoint sitting in the workload Subnet. 

**REMARK:** public access to the storage account is disabled, so the only way in is through a Private Endpoint that sits inside of the Subnet. 

- **Ok back to the Trace:** inside of this private endpoint we can go into the DNS Configuration blade, and see the private IPv4 addresses (which this endpoint has a /32 Subnet Mask), that this endpoint has been assigned.
**What does this tells us?** This tells us the reason why this endpoint never got routed to the Virtual Appliance. The prefix /32 that the endpoints IPv4 address has is more specific than the default Destination route of 0.0.0.0/0 , and the most specific address wins. So what happens is that the endpoint address overrides the default Destination address and routes straight to the Storage Account skipping the Virtual Appliance.

**5 The Name:** The workload found the private IPv4 address by asking Azure DNS for the IP address of the storage account name. Azure DNS checked the private DNS zone and returned the private address to the workload. Traffic then went to the route table, where the 0.0.0.0/0 default route applies to the Subnet. The most specific route wins, so the /32 route for the storage account's private endpoint wins and sends traffic straight to the private endpoint, skipping the virtual appliance. From there, traffic flows through a Private Link to the storage account.

## THE REPLY TO THE TICKET: 
The app reaches the Customer-Data Storage Account in a few steps. It requests the storage account by name, and Azure DNS returns the private IP of the storage account's private endpoint, using the private DNS zone. The packet then checks the route table. The more specific route for that private IP wins over the default 0.0.0.0/0 route to the Virtual Appliance, so the packet goes straight to the private endpoint. From there, it travels through Private Link to the storage account, bypassing the firewall.How the app reaches the customer-data Storage Account comes down to five different paths. Starting with the app looking for a path to the Storage Account, it searches it by name, and Azures DNS looks up the IP Address to the endpoint that the storage account lives off of, and the DNS Zone returns it. The Packet now turns to the Routing Table and checks for the next hop, which is the IPv4 Address to the endpoint because this address is more specific than the default destination address to the Virtual Appliance (0.0.0.0/0). Now the Packet travels through the Private Link and arrives in the customer-data Storage Account.

## WHAT I WOULD FLAG: 

Are the Security Engineers aware that the Customer-Data Storage Account is on a Routing Table set up for Forced Tunneling?
If so, is there an advantage to this instead of inspecting all packets?

## A VISUAL ON THE TRAFFIC PATH: 
<img width="944" height="100" alt="Screenshot 2026-12-22 at 5 39 16 PM" src="https://github.com/user-attachments/assets/120b8e81-3d78-4f25-9751-87fe404a10cf" />




