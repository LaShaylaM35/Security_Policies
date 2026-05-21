Do security groups support both "allow" and "deny" rules? Explain how they handle traffic filtering. No they can only allow traffic and can't create explicit deny rules. You can permit access based on IP addresses and other security groups by controlling access to specifics ports (eg., 22, 80, 443) and defining IP ranges ( IPv4 or IPv6 ) for access.


Describe what happens to all inbound traffic by default, and explain what happens to all outbound traffic by default if left unrestricted. All inbound traffic by default is blocked and outbound all traffic is allowed.


Are EC2 instances internally aware of the security groups applied to them, or are they applied externally? Can one security group be reused across multiple instances? EC2 Instances are not aware of security groups, they are applied externally.












Port 22 (SSH): Access Linux instance via terminal
Port 21 (FTP): Transfer files to a shared folder
Port 80 (HTTP): Access websites without SSL 
Port 443 (HTTPS): Access websites with SSL encryption
Port 3389 (RDP): Remote access to Windows instances
