# Enterprise IT Support & ITSM Ticketing Portfolio
Welcome to my hands-on technical support documentation repository. This portfolio showcases my ability to manage corporate IT infrastructure, execute ITIL-compliant troubleshooting workflows, and maintain robust audit trails using enterprise-grade service desks.

---

## 🛠️ Platform Engine & Tools Architecture
* **Ticketing & ITSM Platform:** Jira Service Management (Cloud Environment)
* **Hypervisor Sandbox:** VMware Workstation Pro (Release 26H1)
* **Host Operating System:** Windows 11 Pro 
* **Core Technical Domains:** Active Directory Domain Services (AD DS), SMB Network Share Permissions, Group Policy Management, Windows Credential Architecture.

---

## 📋 Case Study 1: Break-Fix Incident Lifecycle
### 🔹 Scenario/Situation
A corporate end-user updated their centralized domain login password. Following the update, the user lost all authenticated access to their mapped team file share directory (S: Drive), encountering persistent "Access Denied" errors despite multiple physical system reboots.

### 🔹 Ticket Management Workflow
1. **Triage & Classification:** Logged and categorized the issue under the corporate work type **[System] Incident** due to an active disruption of business continuity.
2. **Prioritization:** Routed to the active Tier 1 support queue with an elevated priority rating due to direct impact on department file access.
3. **Ownership:** Assigned the ticket to myself, transitioning operational status to **In Progress** to avoid ticket overlap.

### 🔹 Technical Resolution Log (Internal Note)
Assisted user via remote session. Diagnosed issue as cached domain credentials interfering with SMB share authentication. 
Opened Windows Credential Manager on the user's local machine and deleted the stale network drive credentials. 
Forced a group policy update via command line using 'gpupdate /force'. 
Verified mapped S: drive successfully re-authenticated using the user's new domain password. Drive access restored.

### 🔹 Visual Validation
### 🔹 Visual Validation
* **Triage & Active State:** ![Jira Incident Queue Log](https://github.com/quincyquaye93-ship-it/IT-Support-and-ITSM-Portfolio/blob/main/Screenshot%202026-05-23%20194718.png?raw=true)
* **Technical Resolution Note:** ![Jira Incident Resolution Log](https://github.com/quincyquaye93-ship-it/IT-Support-and-ITSM-Portfolio/blob/main/Screenshot%202026-05-23%20194818.png?raw=true)

--

## 📋 Case Study 2: Enterprise User Access & Provisioning
### 🔹 Scenario/Situation
The Marketing Director submitted an urgent onboarding service request to provision enterprise access, network shares, and communication tool software licensing structures for an incoming employee starting on Monday morning.

### 🔹 Ticket Management Workflow
1. **Classification:** Categorized as **[System] Service Request with Approvals** to satisfy enterprise compliance tracking.
2. **Compliance Audit:** Verified managerial authorization parameters within the ticket fields before executing privileged operations inside the identity matrix.

### 🔹 Technical Resolution Log (Internal Note)
Account provisioned successfully via Active Directory Domain Services (AD DS).
- Created User Object: mthompson@company.local inside the 'Marketing' Organizational Unit (OU).
- Group Memberships Assigned: 'Marketing-Dept-Share', 'All-Employees-M365', and 'VPN-Standard-Access'.
- Configured initial temporary password with 'User must change password at next logon' attribute enabled for security compliance.
- Mailbox provisioning completed via Exchange Admin Center. Welcome configuration document dispatched to hiring manager.

### 🔹 Visual Validation
* **Access Request Ingestion:** ![Jira Request Queue Log](https://raw.githubusercontent.com/quincyquaye93-ship-it/IT-Support-and-ITSM-Portfolio/175ed2d3f1a54663bb75edcbd7bfec859b07f556/Screenshot%202026-05-23%20201756.png)
* **Provisioning Audit Trail:** ![Jira Request Completion Log](https://raw.githubusercontent.com/quincyquaye93-ship-it/IT-Support-and-ITSM-Portfolio/175ed2d3f1a54663bb75edcbd7bfec859b07f556/Screenshot%202026-05-23%20201854.png)
