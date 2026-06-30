# cloudcomputing
Azure VM Deployment Summary
Region Selection
•	Region Chosen: South India
•	Reasoning:
o	The VM was deployed in South India to ensure proximity to users in that geography, reducing latency and improving performance.
o	Regional choice also impacts availability of VM sizes, compliance requirements, and disaster recovery planning.
Shared Responsibility Model in Azure
The Shared Responsibility Model defines the division of responsibilities between Microsoft (the cloud provider) and I (the customer):
•	Microsoft’s Responsibilities:
o	Physical security of datacenters in South India.
o	Ensuring availability of compute, storage, and networking infrastructure.
o	Maintaining the underlying hypervisor, hardware, and core services.
o	Compliance with regional standards and certifications.
•	Customer’s Responsibilities:
o	Configuring and securing the VM (e.g., SSH keys, admin accounts).
o	Managing OS updates, patches, and application-level security.
o	Controlling access through identity and network rules.
o	Ensuring data protection, backup, and compliance with your organization’s policies.
Application to My VM
For my Ubuntu 24.04 LTS VM (Standard_D2s_v3) in South India:
•	Microsoft secures the datacenter, hardware, and virtualization layer.
•	I am responsible for:
o	Managing the Linux OS (updates, hardening).
o	Configuring SSH authentication and disabling password login.
o	Applying patches and monitoring logs.
o	Defining network security rules and managing attached disks.
