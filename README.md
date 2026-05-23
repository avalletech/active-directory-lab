# Active Directory Lab

> **Status: Work in Progress**
> This lab is currently being built out. Documentation will be updated as each phase is completed.

Virtualization lab focused on deploying Windows Server, configuring Active Directory Domain Services (AD DS), and managing users, groups, and roles in a domain environment.

---

## Lab Goals

- [ ] Deploy Windows Server VM using Hyper-V
- [ ] Promote server to Domain Controller
- [ ] Configure Active Directory Domain Services (AD DS)
- [ ] Create Organizational Units (OUs), user accounts, and security groups
- [ ] Implement role-based access control (RBAC)
- [ ] Join a Windows 10/11 client VM to the domain
- [ ] Configure Group Policy Objects (GPOs)
- [ ] Test user login, permissions, and policy enforcement from the client machine

---

## Planned Environment

| Component | Details |
|-----------|---------|
| Hypervisor | Hyper-V (Windows 10/11 host) |
| Server OS | Windows Server 2022 Evaluation |
| Client OS | Windows 10/11 |
| Domain Name | `lab.local` (planned) |
| DC Role | Active Directory Domain Services, DNS |

---

## What Will Be Documented

- Step-by-step installation and promotion to Domain Controller
- AD structure design (OUs, groups, naming conventions)
- User account creation and group membership
- RBAC implementation with screenshots
- GPO configuration and enforcement testing
- Troubleshooting notes

---

## Skills Being Demonstrated

`Active Directory` `Windows Server` `Hyper-V` `Virtualization` `RBAC` `Group Policy` `Domain Administration` `DNS`

---

## Related Labs

- [Virtualization Lab & AWS EC2](../virtualization-lab) — prerequisite VM setup work
