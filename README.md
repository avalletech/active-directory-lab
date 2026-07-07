# Active Directory Lab

> **Status: Complete** — all phases below have been built and documented.

Virtualization lab focused on deploying Windows Server, configuring Active Directory Domain Services (AD DS), and managing users, groups, and policy enforcement in a domain environment.

---

## Lab Goals

- [x] Deploy Windows Server VM using Hyper-V
- [x] Promote server to Domain Controller
- [x] Configure Active Directory Domain Services (AD DS), DNS, and DHCP
- [x] Create Organizational Units (OUs), user accounts, and security groups
- [x] Implement role-based access control (RBAC)
- [x] Join a Windows client VM to the domain
- [x] Configure and enforce Group Policy Objects (GPOs)
- [x] Verify policy enforcement from the client machine

---

## Environment

| Component   | Details                                        |
| ----------- | ------------------------------------------------ |
| Hypervisor  | Hyper-V                                          |
| Server OS   | Windows Server (DC01)                            |
| Client OS   | Windows 10 (CLIENT01)                            |
| Domain Name | `avalletech.corp`                                |
| DC Roles    | AD DS, DNS, DHCP, File and Storage Services       |

---

## 1. Promoting DC01 to a Domain Controller

Installed and promoted DC01 to the first domain controller in a new forest. The server also runs DNS and DHCP, so Client01 receives its IP configuration and domain DNS server automatically — no manual network setup needed on the client side.

![Server Manager showing AD DS, DHCP, DNS, and File and Storage Services roles installed](01-ad-ds-role-install.png)
![Get-ADDomain output confirming avalletech.corp domain, forest, and PDC emulator](02-dcpromo-configuration.png)

## 2. Joining Client01 to the Domain

Client01 pulls its IP and DNS settings from DC01 via DHCP, then joins the domain.

![ipconfig /all on Client01 showing DHCP-assigned IP and DC01 as DNS server](04-client01-dns-settings.png)
![IPv4 Properties set to obtain IP and DNS automatically](04-client01-dns-settings-first.png)
![System info confirming full device name CLIENT01.avalletech.corp](05-client01-domain-join.png)
![whoami /fqdn confirming domain-authenticated session](06-client01-join-success.png)
![Client01 login screen showing domain sign-in options under AVALLETECH](07-client01-domain-login.png)

## 3. Organizational Units, Users, and Security Groups (RBAC)

Built an `Employees` OU containing user accounts and a security group, implementing role-based access scoped to that OU.

![Domain root in ADUC showing the custom Employees OU alongside default containers](08-ou-structure.png)
![Joe Jack user properties in the Employees OU](09-new-user-creation-joe-jack.png)
![Stan Smith user properties in the Employees OU](09-new-user-creation-stan-smith.png)
![Experts security group membership showing Joe Jack and Stan Smith](10-security-group-membership.png)

## 4. Group Policy (GPOs)

Three GPOs are linked to the Employees OU: **Drive Mapping Policy**, **Employee Desktop Policy**, and **Remote Desktop Access Policy**. The Employee Desktop Policy includes a Control Panel restriction (`Prohibit access to Control Panel and PC settings`, set to Enabled), applied and verified end-to-end on Client01.

![Group Policy Management showing three GPOs linked to the Employees OU](11-gpo-creation.png)
![Prohibit access to Control Panel and PC settings enabled under Employee Desktop Policy](12-gpo-settings.png)
![gpupdate /force on Client01 confirming successful policy refresh](13-client01-gpupdate.png)
![Restrictions dialog on Client01 confirming the policy is enforced](14-gpo-confirmed-applied.png)

---

## Skills Demonstrated

`Active Directory` `Windows Server` `AD DS` `DNS` `DHCP` `Hyper-V` `RBAC` `Group Policy` `Domain Administration`

---

## Related Labs

- [Apache Web Server Lab](https://github.com/avalletech/apache-webserver-lab)