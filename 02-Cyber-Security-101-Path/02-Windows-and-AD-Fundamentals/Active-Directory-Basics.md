# 🏢 Active Directory Fundamentals: Domains, OUs, GPOs, Authentication & Forests

## 🎯 Overview
**Active Directory (AD)** centralizes identity, device, and policy management across Windows enterprise networks. Through **Active Directory Domain Services (AD DS)** on a **Domain Controller (DC)**, administrators organize objects, delegate tasks, enforce security baselines via **Group Policy Objects (GPOs)**, authenticate users via **Kerberos** or **NetNTLM**, and scale across **Trees**, **Forests**, and **Trust Relationships**.

---

## 🧠 Big-Picture Active Directory Architecture
A Windows domain centralizes authentication and policy enforcement around Domain Controllers, organizes identities and machines into containers/OUs, applies settings through GPOs, and scales across multi-domain hierarchies:

```text
+-----------------------------------------------------------------------------+
|                        ACTIVE DIRECTORY ARCHITECTURE                         |
+-----------------------------------------------------------------------------+
|  [Core Identity]    AD DS on Domain Controller (DC) -> Central auth & LDAP  |
|  [Objects]          Users (People/Services), Machines (DC01$), Groups       |
|  [Organization]     Default Containers vs. Organizational Units (OUs)       |
|  [Policy Engine]    Group Policy Objects (GPOs) -> SYSVOL & gpupdate /force |
|  [Auth Protocols]   Kerberos (TGT / TGS / SPN) & NetNTLM (Challenge/Resp)  |
|  [Scaling & Trust]  Domain -> Tree (shared namespace) -> Forest + Trusts     |
+-----------------------------------------------------------------------------+
```

---

## 🏛️ 1. Windows Domains, Domain Controllers & Remote Access

* **Why Use a Domain:** Managing dozens or hundreds of separate workstations and users locally does not scale. A **Windows domain** groups users and computers under centralized administration, storing identities and security policies in **Active Directory (AD)** and hosting AD services on a **Domain Controller (DC)**.
* **Centralized Benefits:** Provides **centralized identity management** (single set of domain credentials across joined machines) and **centralized security policy enforcement**.
* **RDP Connection Format:** When connecting via Remote Desktop (RDP) to a domain machine, specify the domain and account using `DOMAIN\Username` (for example, `CORP\Administrator` or `CORP\jdoe`).

---

## 👤 2. AD DS Objects & Security Principals
**Active Directory Domain Services (AD DS)** acts as a directory catalogue storing network objects. Objects that can be authenticated and granted access to resources are called **security principals**:

* **Users**
  * **People:** Human accounts (such as employees) accessing network resources.
  * **Services:** Accounts dedicated to running services (such as IIS or MSSQL) with privileges scoped to that service.
* **Machines (Computer Accounts)**
  * Every computer joining a domain gets a machine object and acts as a security principal with domain privileges.
  * Machine accounts are local administrators on their assigned machine, use **automatically rotated passwords (typically 120 random characters)**, and follow a `<ComputerName>$` naming pattern (for example, `DC01$`).
* **Security Groups**
  * Group users, machines, and other nested groups to assign permissions to shared folders, printers, or resources cleanly.

### Key Default Security Groups
| Security Group | Role & Privileges |
| :--- | :--- |
| **Domain Admins** | Administrative control over the entire domain, including Domain Controllers |
| **Server Operators** | Can administer Domain Controllers, but cannot modify administrative group memberships |
| **Backup Operators** | Can read/access files on computers to perform backups, bypassing standard file permissions |
| **Account Operators** | Can create or modify accounts within the domain |
| **Domain Users** | Includes all domain user accounts |
| **Domain Computers** | Includes all domain-joined computer accounts |
| **Domain Controllers** | Includes all Domain Controllers in the domain |

---

## 🗂️ 3. ADUC, Default Containers, OUs & Device Segregation
Using **Active Directory Users and Computers (`dsa.msc` / ADUC)** on a DC, administrators view and manage domain objects.

### Default Containers vs. Organizational Units (OUs)
* **Default Containers:** Automatically created containers such as `Builtin`, `Computers` (default landing container for newly joined machines other than DCs), `Domain Controllers`, `ForeignSecurityPrincipals`, `Keys`, `LostAndFound`, `Managed Service Accounts`, `Program Data`, `System`, and `Users`.
* **Organizational Units (OUs):** Container objects used to group users and computers for applying policies and delegating administration (for example, `IT`, `Management`, `Marketing`, `Research and Development`, `Sales`, `Workstations`, and `Servers`). A user belongs to a **single OU at a time**, whereas a user can belong to **many Security Groups**.

### Segregating Machines by Role
Rather than leaving all machines in the default `Computers` container, separating devices into dedicated OUs lets administrators apply tailored baselines:
1. **Workstations:** Everyday user endpoints (laptops/desktops) where standard work happens; privileged accounts should not sign into standard workstations.
2. **Servers:** Hosts providing network or application services (such as web or database servers).
3. **Domain Controllers:** High-sensitivity servers managing the domain and holding password hashes for domain accounts; kept in the `Domain Controllers` OU.

---

## 🔐 4. Accidental Deletion Protection, Delegation & PowerShell

### Deleting Protected OUs
1. OUs have **Protect object from accidental deletion** enabled by default, causing a privilege/protection error when deletion is attempted.
2. In ADUC, enable **View > Advanced Features**.
3. Right-click the target OU > **Properties** > **Object** tab, uncheck **Protect object from accidental deletion**, click **OK**, and delete the OU (removing child objects under it as well).

### Delegating Control Over an OU
**Delegation** grants targeted administrative tasks on an OU without handing out full Domain Admin rights:
1. Right-click the target OU (for example, `Sales`) > **Delegate Control...**
2. In the **Delegation of Control Wizard**, click **Add...**, type the target user/group name (for example, `helpdesk_user`), click **Check Names**, and click **OK**.
3. Select common tasks—such as **Reset user passwords and force password change at next logon**—and finish the wizard.

### Resetting Passwords via PowerShell
When a delegated user does not have GUI access to ADUC, password resets and forced password changes can be performed in **PowerShell**:

```powershell
# Reset a target user's password interactively as a SecureString
PS C:\Users\helpdesk_user> Set-ADAccountPassword target_user -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose

# Force the user to change their password at next logon
PS C:\Users\helpdesk_user> Set-ADUser -ChangePasswordAtLogon $true -Identity target_user -Verbose
```

---

## 📜 5. Group Policy Objects (GPOs), Distribution & Practical Examples

### How GPOs Work
* **Group Policy Objects (GPOs)** hold collections of **Computer Configuration** and **User Configuration** settings applied to linked domains or OUs.
* **Inheritance & Scope:** Linking a GPO to a domain or OU applies its settings to that scope and child OUs beneath it (though a User Configuration GPO linked to a root domain has no effect on an OU that only contains computer objects, and vice versa).
* **Security Filtering:** Controls which users, groups, or computers receive the GPO (defaulting to **Authenticated Users**).
* **Replication & Refresh:** GPOs replicate over the **`SYSVOL`** share (`C:\Windows\SYSVOL\sysvol\`) on DCs. Periodic client refresh can take up to ~2 hours, or can be forced immediately via:
  ```powershell
  gpupdate /force
  ```

### Example GPO Configurations
1. **Restrict Control Panel Access (Non-IT Users):**
   * Create a GPO (for example, `Restrict Control Panel Access`) and edit **User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings** -> **Enabled**.
   * Link the GPO to non-IT OUs (such as `Management`, `Marketing`, and `Sales`) while leaving `IT` unlinked so IT staff retain access.
2. **Automatic Screen Lock After 5 Minutes of Inactivity:**
   * Create a GPO (for example, `Auto Lock Screen`) and edit **Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Interactive logon: Machine inactivity limit** -> **300 seconds** (5 minutes).
   * Link the GPO to the root domain (or target machine OUs) so all in-scope machines inherit the timeout.

---

## 🔑 6. Domain Authentication: Kerberos vs. NetNTLM
Domain controllers verify domain credentials using **Kerberos** (the modern default protocol) or **NetNTLM** (a legacy challenge-response protocol kept for compatibility, though considered weak/obsolete compared to Kerberos).

### Kerberos Authentication Flow (TGT & TGS)

```text
Kerberos Flow:
  [1. Request TGT]  Client (Username + Timestamp enc. w/ User Hash) ---> KDC (DC)
  [2. TGT + SessK]  Client <--- KDC (TGT enc. w/ krbtgt Hash + Session Key)
  [3. Request TGS]  Client (Username + Timestamp enc. w/ SessK + TGT + SPN) ---> KDC
  [4. TGS + SvcK]   Client <--- KDC (TGS enc. w/ Service Owner Hash + Svc Session Key)
  [5. Service Auth] Client (Username + Timestamp enc. w/ SvcK + TGS) ---> Target Service
```

1. **Request TGT:** The client sends its username and a timestamp encrypted with a key derived from the user's password hash to the **Key Distribution Center (KDC)** on the DC.
2. **Receive TGT & Session Key:** The KDC validates the request and returns a **Ticket Granting Ticket (TGT)**—encrypted with the **`krbtgt`** account's hash so the client cannot read/alter it—along with a **Session Key** containing a copy inside the encrypted TGT.
3. **Request TGS:** To reach a service (such as a file share, web app, or database), the client sends its username, a timestamp encrypted with the Session Key, its TGT, and the target **Service Principal Name (SPN)** (for example, `MSSQL/SRV`) to the KDC.
4. **Receive TGS & Service Session Key:** The KDC issues a **Ticket Granting Service (TGS)** ticket—encrypted with the **Service Owner** account's password hash—plus a **Service Session Key**.
5. **Authenticate to Service:** The client presents the TGS and an authenticator to the service, which decrypts the TGS using its account hash and validates the Service Session Key.

### NetNTLM Challenge-Response Flow

```text
NetNTLM Flow (Domain Account):
  1. Client -------- Authentication Request --------> Server
  2. Client <------- NTLM Challenge (Random) ------- Server
  3. Client -------- NTLM Response (Hash+Chall) ---> Server
  4.                                                Server -- Challenge + Response --> DC
  5.                                                Server <-- Allow / Deny Auth ----- DC
  6. Client <------- Allow / Deny Auth ------------- Server
```

1. The client sends an authentication request to the target server.
2. The server generates a random **Challenge** and sends it to the client.
3. The client combines its **NTLM password hash** with the **Challenge** (and other data) to compute a **Response** and sends it to the server.
4. For a domain account, the server forwards the Challenge and Response to the **Domain Controller** (for a local account, the server checks directly against its local **SAM** hash store).
5. The DC recalculates the expected response using the stored NTLM hash and Challenge, compares it to the client's Response, and sends an allow/deny result back to the server.
6. The server forwards the authentication decision to the client.

* **Password/Hash Transit:** In NetNTLM, the user's raw password or NTLM hash is never sent directly over the wire during the challenge-response exchange.

---

## 🌐 7. Domains, Trees, Forests & Trust Relationships

```text
Domain vs. Tree vs. Forest:

  [Single Domain]                 [Domain Tree]                    [Forest]
    corp.local                     corp.local                   CORP Tree    ACME Tree
   (DC-ROOT)                    (DC-ROOT)                  corp.local    acme.local
                                 /       \                   /     \      /     \
                     uk.corp.local   us.corp.local       uk..    us..  eu..  asia..
                        (DC-UK)         (DC-US)
```

* **Domain:** A logical administrative boundary sharing a single AD database and namespace (for example, `corp.local`).
* **Tree:** Multiple domains that share a **contiguous namespace** (for example, `corp.local` as root with subdomains `uk.corp.local` and `us.corp.local`), allowing regional separation and independent policies while remaining part of one tree.
* **Forest:** A collection of one or more **domain trees with different namespaces** joined into the same AD environment (for example, merging `corp.local` and `acme.local` into a single forest).
* **Enterprise Admins:** A security group with administrative privileges across **all domains** in a forest (whereas **Domain Admins** scope to a single domain).
* **Trust Relationships:** Mechanisms allowing authenticated identities in one domain to access authorized resources in another domain:
  * **One-way trust:** If `Domain AAA` trusts `Domain BBB`, users in `BBB` can be authorized to access resources on `AAA` (**Trust Direction** points `AAA -> BBB`, while **Access Direction** goes `BBB -> AAA`).
  * **Two-way trust:** Both domains mutually trust each other (formed by default between domains within a tree or forest), though a trust relationship alone does not automatically grant access without explicit permissions.

---

## 🛡️ Security & Defensive Perspective

* **High-Privilege Group Hygiene (`Domain Admins` & `Enterprise Admins`):** Accounts in `Domain Admins` and `Enterprise Admins` hold near-total control over single domains or entire forests. Defenders strictly limit membership in these groups, avoid using privileged accounts on standard workstations, and monitor group changes closely.
* **Delegation & GPO Misconfiguration Risks:** Over-broad OU delegations or loosely scoped GPOs—such as linking policies to unintended OUs, leaving weak password/lockout baselines, or applying risky settings—can create privilege escalation paths or operational disruptions. Reviewing GPO **Scope**, **Security Filtering**, and **Delegation** tabs regularly helps catch drift.
* **Hardening Authentication (Kerberos vs. NetNTLM):** Because NetNTLM relies on legacy cryptographic mechanisms vulnerable to relay and offline cracking attacks compared to Kerberos, defenders work toward disabling or restricting legacy NetNTLM authentication where safe and protecting sensitive service accounts and `krbtgt` credentials.
* **Cross-Domain Trust Boundaries:** Forest and domain trusts expand access paths across organizational or regional boundaries. Defenders treat trust links as explicit security boundaries and verify that resource permissions on target systems remain tightly scoped rather than assuming trust equals automatic access.
