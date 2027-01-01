# Routing Traffic by Path with Azure Application Gateway

## Objective

Deploy an Azure Application Gateway in East US with a public frontend IP and two Windows backend virtual machines running IIS, then validate path-based routing to an Images Server and a Videos Server.

## Resources Created

- Application Gateway `appgateway`, Standard V2, availability zones 1, 2, and 3, East US
- Frontend public IP address `gatewayip`, `40.121.122.178`
- Virtual network `net1` with address space `10.1.0.0/16`
- Windows virtual machines `vm1` and `vm2`, Standard B2s, Windows Server 2025 Datacenter
- Network security group `vm1-nsg`

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Review the virtual network

Reviewed `net1` and its subnets for the Application Gateway and the backend pool.

![Virtual network overview](images/02-virtual-network-overview.png)

### 2. Deploy the Application Gateway

Provisioned `appgateway` in the gateway subnet with the Standard V2 tier, zone redundancy across zones 1, 2, and 3, and frontend public IP address `40.121.122.178`.

![Application Gateway overview](images/03-application-gateway-overview.png)

### 3. Install IIS on the backend virtual machines

Connected to `vm1` and `vm2` over Remote Desktop and installed the Web Server (IIS) role on both machines.

![Install IIS on VM1](images/04-install-iis-vm1.png)

![Install IIS on VM2](images/05-install-iis-vm2.png)

### 4. Configure the server web content

Created the Images Server content under the `images` folder on `vm1` and the Videos Server content under the `videos` folder on `vm2`.

![Images Server content](images/06-images-server-content.png)

![Videos Server content](images/07-videos-server-content.png)

### 5. Verify the backend virtual machines

Reviewed both virtual machines in the portal. `vm1` used private IP address `10.1.0.4` and `vm2` used private IP address `10.1.0.5` in the backend pool subnet.

![VM1 overview](images/08-vm1-overview.png)

![VM2 overview](images/09-vm2-overview.png)

## Validation

Browsed to `http://40.121.122.178/images/Default.html` and received the Images Server page from `vm1`, then browsed to `http://40.121.122.178/videos/Default.html` and received the Videos Server page from `vm2`, confirming path-based routing through the Application Gateway.

![Validate Images Server routing](images/10-validate-images-server-routing.png)

![Validate Videos Server routing](images/11-validate-videos-server-routing.png)

## Key Learnings

- Azure Application Gateway Standard V2 deployment
- Dedicated gateway and backend pool subnets
- Installing IIS on Windows backend virtual machines
- Path-based routing rules for different content paths
- Validating Layer 7 routing through a frontend public IP
