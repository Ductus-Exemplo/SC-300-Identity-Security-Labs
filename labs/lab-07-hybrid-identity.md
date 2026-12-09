---
layout: default
title: "Lab 07 - Implementing and Troubleshooting Hybrid Identity"
description: "Hands-on implementation of Microsoft Entra Connect Sync and Cloud Sync in a personal Hyper-V environment."
permalink: /labs/lab-07-hybrid-identity/
---

# Lab 07 — Implementing and Troubleshooting Hybrid Identity

**Certification:** Microsoft SC-300  
**Category:** Identity and Access Management (IAM)  
**Environment:** Personal Hyper-V Home Lab  
**Status:** Core implementation completed; monitoring investigations ongoing

## Project Overview

As part of my Microsoft SC-300 learning journey, I implemented a hybrid identity environment connecting on-premises Active Directory Domain Services (AD DS) with Microsoft Entra ID.

Rather than using the preconfigured Azure virtual machines described in the official lab, I adapted the exercise to my personal Hyper-V environment.

Starting with an unconfigured Windows Server, I established the required Active Directory and DNS infrastructure and deployed a dedicated synchronization server.

I implemented both **Microsoft Entra Connect Sync** and **Microsoft Entra Cloud Sync**, configuring separate synchronization scopes to explore how the two technologies can coexist.

During deployment, I encountered a Group Managed Service Account (gMSA) configuration error, which required investigation into Active Directory security context, domain connectivity, and service account permissions.

The core implementation was successful, with users synchronized into Microsoft Entra ID. Further investigation of synchronization logs, provisioning events, and identity lifecycle changes remains ongoing.

## Project Objectives

- Build an on-premises Active Directory environment using Hyper-V.
- Integrate Active Directory with Microsoft Entra ID.
- Implement Connect Sync and Cloud Sync with separate synchronization scopes.
- Troubleshoot hybrid identity configuration issues.
- Develop practical identity monitoring and security investigation skills.

## Technologies Used

Microsoft Hyper-V · Windows Server · Active Directory Domain Services · DNS · Microsoft Entra ID · Microsoft Entra Connect Sync · Microsoft Entra Cloud Sync · PowerShell

## Reference

[Microsoft SC-300 — Lab 07: Add Hybrid Identity](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_07_AddHybridIdentityWithAzureADConnect.html)


---

## Infrastructure and Architecture

### Lab Environment

I built the hybrid identity environment using two Windows Server virtual machines hosted on my personal Hyper-V infrastructure.

Unlike the original Microsoft SC-300 lab, which provides preconfigured Azure virtual machines, my implementation required configuring the on-premises identity infrastructure.

| Server | Role | Responsibilities |
|---|---|---|
| SERVER01 | Domain Controller | Active Directory Domain Services, DNS, user and group management |
| SYNC01 | Synchronization Server | Microsoft Entra Connect Sync and Microsoft Entra Cloud Sync provisioning agent |

### Architecture Design

The on-premises Active Directory environment serves as the source for synchronized identities.

SERVER01 provides directory and DNS services, while SYNC01 hosts the synchronization components responsible for integrating the on-premises directory with Microsoft Entra ID.

Both synchronization technologies were retained within the same lab environment, with separate synchronization scopes to avoid conflicting object management.

![Hyper-V Lab Infrastructure](../images/lab-07/hyper-v-infrastructure.png)

![Active Directory OU Structure](../images/lab-07/active-directory-ou-structure.png)
### Network and Domain Configuration

Successful integration required:

- Network connectivity between SYNC01 and SERVER01.
- Correct Active Directory DNS configuration.
- Domain membership for the synchronization server.
- Internet connectivity to Microsoft Entra services over HTTPS.

I learned that correct DNS configuration and domain authentication are foundational requirements for hybrid identity synchronization.

### Technical Design Decisions

**1. Local virtualization:** I used Hyper-V rather than deploying the lab's prescribed Azure virtual machines.

**2. Dedicated synchronization server:** I separated domain controller responsibilities from synchronization services.

**3. Dual synchronization technologies:** I implemented both Entra Connect Sync and Cloud Sync to compare their architecture and operational behavior.

**4. Separate synchronization scopes:** I configured distinct object scopes to prevent overlapping synchronization responsibilities.

### PowerShell Diagnostics

The following commands were used or reviewed during infrastructure troubleshooting:

```powershell
# Review network and DNS configuration
ipconfig /all

# Verify domain membership
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain

# Check Active Directory secure channel
Test-ComputerSecureChannel -Verbose

# Verify HTTPS connectivity
Test-NetConnection login.microsoftonline.com -Port 443
```

### Implementation Outcome

The hybrid identity infrastructure was operational, and synchronized users were visible in Microsoft Entra ID.

Both Entra Connect Sync and Cloud Sync were retained for further learning, monitoring, and troubleshooting.

---

## Hybrid Identity Synchronization Implementation

### Microsoft Entra Connect Sync

I implemented Microsoft Entra Connect Sync on SYNC01 to synchronize selected on-premises Active Directory identities into Microsoft Entra ID.

The implementation involved:

- Connecting the on-premises Active Directory environment to Microsoft Entra ID.
- Configuring synchronization and organizational unit (OU) filtering.
- Defining the scope of identities managed by Connect Sync.
- Verifying synchronized user accounts in Microsoft Entra ID.
- Reviewing the synchronization scheduler and management tools.

**PowerShell commands used for synchronization administration:**

```powershell
Import-Module ADSync

Get-ADSyncScheduler

Start-ADSyncSyncCycle -PolicyType Delta
```

The delta synchronization command requests a synchronization cycle for changes since the previous synchronization.

### Microsoft Entra Cloud Sync

I extended the original SC-300 lab by implementing Microsoft Entra Cloud Sync alongside Connect Sync.

This involved:

- Installing the Microsoft Entra provisioning agent on SYNC01.
- Registering the agent with Microsoft Entra ID.
- Configuring the Group Managed Service Account (gMSA).
- Establishing a separate synchronization scope.
- Creating a cloud-managed synchronization configuration.
- Verifying that selected users were synchronized into Microsoft Entra ID.

Cloud Sync uses an on-premises provisioning agent while synchronization configuration and orchestration are managed through Microsoft Entra services.

### Synchronization Coexistence

A key technical decision was retaining both synchronization technologies for comparison and hands-on learning.

I configured separate synchronization scopes so that Connect Sync and Cloud Sync would not independently manage the same directory objects.

This allowed me to explore their differences in architecture, configuration, and monitoring without immediately migrating from one solution to the other.

### Implementation Results

The following outcomes were achieved:

- Microsoft Entra Connect Sync implemented.
- Microsoft Entra Cloud Sync implemented.
- Both technologies retained within the Hyper-V lab.
- Selected on-premises user accounts synchronized into Microsoft Entra ID.
- No synchronization errors reported during the final verification.

Detailed object-level monitoring, attribute-change testing, and synchronization troubleshooting remain ongoing.

### Evidence

![Microsoft Entra Connect Sync configuration](../images/lab-07/connect-sync-configuration.png)

![Microsoft Entra Cloud Sync Agent](../images/lab-07/cloud-sync-agent.png)

![Microsoft Entra Synced Users](../images/lab-07/entra-synced-users.png)


## Troubleshooting — Cloud Sync gMSA Configuration

### Issue Encountered

During Microsoft Entra Cloud Sync provisioning agent configuration, I encountered the following error:

> Error while configuring permissions on gMSA. Error: Current security context is not associated with an Active Directory domain/forest.

The error prevented the provisioning agent configuration from completing successfully.

### Root Cause

The configuration was being performed while signed into SYNC01 using a **local administrator account instead of an Active Directory domain administrative account**.

Although the local account had administrative permissions on the server, it did not provide the required domain security context for configuring the Group Managed Service Account (gMSA).

### Resolution

I corrected the administrative security context by using an appropriate domain administrator account to complete the provisioning agent configuration.

After correcting the account context, the configuration succeeded and users were successfully synchronized into Microsoft Entra ID.

### Troubleshooting and Validation

The investigation focused on:

- Identifying the account used during provisioning agent configuration.
- Differentiating local administrator privileges from domain administrative permissions.
- Validating domain membership and Active Directory connectivity.
- Reviewing the permissions required for gMSA configuration.

Useful diagnostic commands included:

```powershell
whoami

Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain

Test-ComputerSecureChannel -Verbose
```

### Key Lessons Learned

- Local administrator privileges do not automatically provide Active Directory administrative permissions.
- Hybrid identity configuration requires the correct administrative security context.
- Group Managed Service Accounts depend on Active Directory permissions and domain infrastructure.
- Identifying the execution context is an important first step when troubleshooting identity infrastructure.
- Administrative privileges should be limited to the required configuration tasks.

### Security Perspective

Using the correct administrative identity is essential when deploying hybrid identity services.

Organizations should distinguish between local, domain, and cloud administrative privileges and apply least-privilege principles to each.

From a security operations perspective, unexpected privileged logons, failed service account configuration, and changes to synchronization infrastructure are important activities to investigate.

---

## Security Perspective

Hybrid identity extends the security boundary between on-premises Active Directory and Microsoft Entra ID.

This implementation highlighted several important identity security considerations:

- **Privileged access:** Synchronization services require appropriately scoped administrative permissions.
- **Service account security:** Group Managed Service Accounts reduce reliance on manually managed service account passwords.
- **Synchronization scope:** Incorrect configuration may result in unintended identity synchronization or conflicting management of directory objects.
- **Infrastructure security:** Domain controllers and synchronization servers are critical identity infrastructure requiring appropriate protection and monitoring.
- **Identity lifecycle:** Changes to on-premises user accounts can affect synchronized cloud identities and potentially downstream access.

### SOC and Identity Security Relevance

From a security operations perspective, activities worth monitoring include:

- Unexpected changes to synchronization configurations.
- Unauthorized modifications to privileged or synchronized accounts.
- Provisioning failures and unexpected account changes.
- Suspicious administrative logons to synchronization infrastructure.
- Changes to synchronization service accounts and permissions.

This reinforced the importance of correlating on-premises identity events with Microsoft Entra ID activity.

## Synchronization Monitoring

Following implementation, I began exploring the tools available for investigating synchronization activity.

| Tool | Investigation Purpose |
|---|---|
| Microsoft Entra audit logs | Administrative and directory configuration changes |
| Microsoft Entra provisioning logs | Cloud Sync object-level provisioning activity |
| Synchronization Service Manager | Connect Sync imports, synchronization, exports, and errors |
| Windows Event Viewer | Local service and operational events |
| PowerShell | Connectivity, configuration, and synchronization diagnostics |

### Key Learning

Administrative audit logs and synchronization provisioning logs serve different purposes.

For example, an audit log may record a synchronization configuration change, while a provisioning log may provide details about how an individual user object was processed.

I identified these monitoring capabilities for further investigation. Detailed object-level synchronization tracing remains an ongoing learning activity.

## Implementation Results

The following outcomes were achieved:

- Built a hybrid identity lab using personal Hyper-V infrastructure.
- Configured Active Directory Domain Services and DNS.
- Implemented Microsoft Entra Connect Sync and Cloud Sync.
- Established separate synchronization scopes.
- Resolved a Cloud Sync gMSA configuration error caused by using a local rather than an appropriate domain administrative account.
- Successfully synchronized on-premises users into Microsoft Entra ID.
- Verified synchronization without reported errors at the final validation point.

## Future Improvements

The following activities are planned but have not yet been completed:

- Investigate individual user provisioning events.
- Trace attribute changes through Connect Sync and Cloud Sync.
- Test group membership and password synchronization.
- Examine agent trace logs and synchronization errors.
- Deploy a Windows 11 virtual machine and configure hybrid join.
- Explore Conditional Access policies using device identity.
- Investigate migration of selected users between synchronization technologies.

## Personal Reflection

Adapting the original SC-300 lab to my own Hyper-V environment required me to understand the infrastructure supporting hybrid identity.

The gMSA configuration issue demonstrated the importance of administrative security context and structured troubleshooting.

Implementing both synchronization technologies also helped me understand the relationship between on-premises Active Directory and Microsoft Entra ID.

The next learning objective is to move beyond confirming successful synchronization and develop the ability to investigate individual identity changes throughout the synchronization process.
