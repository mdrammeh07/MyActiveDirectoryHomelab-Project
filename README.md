# MyActiveDirectoryHomelab-Project
RBAC AD Project

# Active Directory Home Lab

A self-built Active Directory environment covering domain controller promotion, DHCP, NAT/routing, OU and account structure, and bulk user provisioning with PowerShell — built end-to-end in VirtualBox as a hands-on complement to my cybersecurity homelab work.

## Overview

This lab stands up a Windows Server domain controller for a new forest (`mydomain.com`), configures it to route and DHCP-serve an isolated internal network, organizes accounts into a dedicated admin OU, bulk-generates test users with a PowerShell script, and joins a client VM to the domain to confirm the whole stack works together.

**Environment**
- Hypervisor: VirtualBox (Internal Network + NAT adapters)
- Domain Controller: Windows Server, forest `mydomain.com`
- Client: Windows 10/11 VM joined to the domain
- Roles configured: AD DS, Remote Access (Routing/NAT), DHCP Server
- Automation: PowerShell (`AD_PS` bulk user-creation script)

## Build Walkthrough

### Phase 1 — Lab Network Foundation

Before any Windows Server roles go in, the VM networking has to be right. The DC's virtual NIC is attached to a VirtualBox **Internal Network**, which isolates the lab from the host machine and the outside world, and is then given a static IP so every service configured afterward has a fixed address to point to.

![01-dc-vm-network-adapter.png](screenshots/01-dc-vm-network-adapter.png)

Configuring the DC virtual machine's network adapter in VirtualBox — Adapter 1 is attached to an **Internal Network** so the domain controller and future client VMs share an isolated lab segment that never touches the host network.

![02-network-connections-panel.png](screenshots/02-network-connections-panel.png)

Windows Network Connections on the DC, showing two virtual NICs: an `INTERNAL` adapter (for the isolated lab segment) and a NAT-facing adapter used for outbound internet access.

![03-internal-adapter-properties.png](screenshots/03-internal-adapter-properties.png)

Opening Properties on the `INTERNAL` adapter to configure it for the domain controller role.

![04-internal-adapter-static-ip.png](screenshots/04-internal-adapter-static-ip.png)

Assigning a static IPv4 address to the `INTERNAL` adapter. Every service that follows — AD DS, DNS, DHCP, and NAT — depends on the DC having a fixed address on this segment.

### Phase 2 — Promoting the Server to a Domain Controller

With networking in place, the **Active Directory Domain Services** role goes on and the server is promoted to stand up a brand-new forest, `mydomain.com`, rather than joining an existing one. This is the core of the lab — once this step succeeds, the DC hosts AD DS, and Active Directory Users and Computers becomes available for managing the domain.

![05-add-ad-ds-role-select-server.png](screenshots/05-add-ad-ds-role-select-server.png)

Add Roles and Features Wizard — selecting the DC as the destination server before installing the **Active Directory Domain Services (AD DS)** role.

![06-ad-ds-installation-progress.png](screenshots/06-ad-ds-installation-progress.png)

AD DS installing, along with Group Policy Management and the RSAT AD DS/AD LDS administration tools.

![07-add-new-forest.png](screenshots/07-add-new-forest.png)

Active Directory Domain Services Configuration Wizard — choosing **"Add a new forest"** to stand up a brand-new AD forest (`mydomain.com`) rather than joining an existing one.

![08-forest-domain-functional-level.png](screenshots/08-forest-domain-functional-level.png)

Setting the forest and domain functional level to Windows Server 2016.

![09-prerequisites-check-passed.png](screenshots/09-prerequisites-check-passed.png)

Prerequisites check passing before the domain controller promotion runs.

![10-aduc-default-containers.png](screenshots/10-aduc-default-containers.png)

First look at **Active Directory Users and Computers (ADUC)** right after promotion, showing the default containers Windows creates automatically (Builtin, Computers, Domain Controllers, etc.).

![11-dc-promotion-success.png](screenshots/11-dc-promotion-success.png)

Confirmation that the server was successfully promoted and is now the domain controller for `mydomain.com`.

### Phase 3 — Creating the Admin OU and First Privileged Account

Rather than leaving accounts in the default Users container, a dedicated `_ADMINS` organizational unit is created and the first privileged account is placed inside it. Separating admin accounts from standard users this way is standard practice — it makes delegation, auditing, and Group Policy scoping much cleaner later on.

![12-new-admin-user-object.png](screenshots/12-new-admin-user-object.png)

Creating the first privileged account, targeted at a new `_ADMINS` organizational unit rather than the default Users container.

![13-admin-user-created.png](screenshots/13-admin-user-created.png)

The new admin account listed in ADUC, with the standard management actions available (reset password, add to group, disable account, etc.).

![14-user-properties-dialog.png](screenshots/14-user-properties-dialog.png)

Reviewing the account's Properties — General, Account, Member Of, and related tabs — to confirm the attributes were set correctly.

![15-admins-ou-created.png](screenshots/15-admins-ou-created.png)

The `_ADMINS` organizational unit created under the domain, used to separate privileged accounts from standard user accounts for cleaner delegation and GPO scoping later on.

### Phase 4 — Adding Remote Access for NAT

For client VMs on the internal network to reach the internet, the DC needs to route traffic for them. The **Remote Access** server role (specifically the Routing role service) is installed as the prerequisite for enabling NAT.

![16-add-roles-installation-type.png](screenshots/16-add-roles-installation-type.png)

Back in Server Manager, starting the Add Roles and Features Wizard again — this time to add the **Remote Access** role.

![17-remote-access-destination-server.png](screenshots/17-remote-access-destination-server.png)

Selecting `DC.mydomain.com` as the destination server for the Remote Access role.

![18-server-roles-list.png](screenshots/18-server-roles-list.png)

Server roles list confirming AD DS is already installed, with Remote Access available to add next.

![19-select-remote-access-role.png](screenshots/19-select-remote-access-role.png)

Selecting the **Remote Access** server role.

![20-routing-role-service-dependency.png](screenshots/20-routing-role-service-dependency.png)

Adding the role services that Routing depends on (LAN Routing, RAS Connection Manager Administration Kit) — required before NAT can be enabled.

![21-remote-access-before-you-begin.png](screenshots/21-remote-access-before-you-begin.png)

Remote Access role installation — the wizard's overview step.

![22-remote-access-feature-install-progress.png](screenshots/22-remote-access-feature-install-progress.png)

Remote Access feature installation in progress.

![23-select-role-services-routing.png](screenshots/23-select-role-services-routing.png)

Selecting **Routing** under the Remote Access role services — this is the piece that provides NAT.

![24-rras-configure-launch.png](screenshots/24-rras-configure-launch.png)

Launching **"Configure and Enable Routing and Remote Access"** from the Routing and Remote Access console.

### Phase 5 — Configuring NAT

With Remote Access installed, the Routing and Remote Access Server Setup Wizard configures **Network Address Translation (NAT)**, mapping the internal segment (172.16.0.1) to the outbound interface so lab VMs get internet access without being directly exposed.

![25-rras-wizard-nat-selection.png](screenshots/25-rras-wizard-nat-selection.png)

Routing and Remote Access Server Setup Wizard — choosing **Network Address Translation (NAT)** so VMs on the internal segment can reach the internet through the DC.

![26-rras-nat-public-interface-select.png](screenshots/26-rras-nat-public-interface-select.png)

Selecting the public-facing interface that NAT will use to reach the internet.

![27-rras-nat-internal-interface-confirm.png](screenshots/27-rras-nat-internal-interface-confirm.png)

Confirming the `INTERNAL` interface (172.16.0.1) as the NAT'd side of the connection.

![28-rras-configured-success.png](screenshots/28-rras-configured-success.png)

Routing and Remote Access reporting the server is successfully configured.

### Phase 6 — Installing DHCP

Static IPs work for infrastructure, but clients need to get addresses automatically. The **DHCP Server** role is added next, with a post-install configuration step flagged as required before it can start leasing addresses.

![29-add-dhcp-role-select-server.png](screenshots/29-add-dhcp-role-select-server.png)

Add Roles and Features Wizard — adding the **DHCP Server** role.

![30-dhcp-role-selected.png](screenshots/30-dhcp-role-selected.png)

DHCP Server checked in the server roles list.

![31-dhcp-install-progress-postinstall.png](screenshots/31-dhcp-install-progress-postinstall.png)

DHCP Server installed. Server Manager flags that the post-install configuration wizard still needs to run before the service is usable.

### Phase 7 — Building the DHCP Scope

A new scope is built for the internal network: an address pool starting at `172.16.0.100`, exclusions, a lease duration, and DHCP options for the default gateway (`172.16.0.1`, matching the NAT configuration) and DNS (`mydomain.com`). Once activated, the DC can hand out full network configuration to any client that connects.

![32-dhcp-console-new-scope.png](screenshots/32-dhcp-console-new-scope.png)

Opening the DHCP console and starting **New Scope…** to define the address pool the internal network will hand out.

![33-new-scope-wizard-name.png](screenshots/33-new-scope-wizard-name.png)

Naming the new DHCP scope.

![34-new-scope-wizard-name-confirm.png](screenshots/34-new-scope-wizard-name-confirm.png)

Confirming the scope name and description.

![35-new-scope-address-range.png](screenshots/35-new-scope-address-range.png)

Defining the address range DHCP will lease to clients, starting at `172.16.0.100`.

![36-new-scope-exclusions.png](screenshots/36-new-scope-exclusions.png)

Configuring exclusion ranges — addresses in the pool that DHCP should never hand out (e.g., ones reserved for static assignments).

![37-new-scope-lease-duration.png](screenshots/37-new-scope-lease-duration.png)

Setting the DHCP lease duration for clients on this scope.

![38-new-scope-configure-options-prompt.png](screenshots/38-new-scope-configure-options-prompt.png)

Choosing to configure DHCP options (gateway, DNS) now rather than later.

![39-new-scope-default-gateway.png](screenshots/39-new-scope-default-gateway.png)

Setting the default gateway option to `172.16.0.1` — the DC's internal NIC, matching the NAT configuration from the RRAS phase.

![40-new-scope-dns-domain.png](screenshots/40-new-scope-dns-domain.png)

Setting the parent DNS domain (`mydomain.com`) and DNS server that scope clients will use.

![41-dhcp-console-actions-menu.png](screenshots/41-dhcp-console-actions-menu.png)

Reviewing DHCP console options — bindings, authorization, backup — after the scope is built.

![42-dhcp-scope-active.png](screenshots/42-dhcp-scope-active.png)

The new scope active and ready to lease addresses to clients.

### Phase 8 — Lab Hardening / Quality-of-Life Tweaks

A small housekeeping step — disabling Internet Explorer Enhanced Security Configuration so the server doesn't fight back during in-lab browsing and testing.

![43-ie-esc-server-properties.png](screenshots/43-ie-esc-server-properties.png)

Server Properties — turning off Internet Explorer Enhanced Security Configuration for smoother in-lab browsing and testing.

### Phase 9 — Bulk-Provisioning Test Users with PowerShell

Manually creating dozens of test accounts through ADUC doesn't scale, so [Josh Madakor's `AD_PS` project](https://github.com/joshmadakor1/AD_PS) — an open-source PowerShell script that reads a list of names and generates matching AD accounts — is used to populate the domain quickly and realistically. The script is reviewed before running (edit variables, name source, target OU) and run from PowerShell ISE as Administrator, producing a full batch of new accounts in ADUC.

![44-ipconfig-release-internal-adapter.png](screenshots/44-ipconfig-release-internal-adapter.png)

Running `ipconfig /release` on the `INTERNAL` adapter to force a fresh DHCP negotiation and confirm the new scope is actually handing out leases.

![45-ad-ps-github-repo.png](screenshots/45-ad-ps-github-repo.png)

Pulling down [Josh Madakor's `AD_PS`](https://github.com/joshmadakor1/AD_PS) project — an open-source PowerShell script for bulk-generating realistic AD user accounts — to populate the domain with test users instead of creating them one at a time.

![46-ad-ps-repo-files.png](screenshots/46-ad-ps-repo-files.png)

The downloaded `AD_PS-master` folder: the `1_CREATE_USERS.ps1` script and a seed list of names it reads from.

![47-names-list-seed-file.png](screenshots/47-names-list-seed-file.png)

The `names.txt` seed file the script uses to generate accounts — Muhammed's own name seeded in first, followed by a list of randomly generated names.

![48-windows-admin-tools-menu.png](screenshots/48-windows-admin-tools-menu.png)

Launching PowerShell ISE as Administrator from the Windows Administrative Tools menu to run the script.

![49-create-users-script-top.png](screenshots/49-create-users-script-top.png)

Reviewing the top of `1_CREATE_USERS.ps1` — the variables that need to be edited for this environment (name source file, default password, target OU).

![50-create-users-script-editing.png](screenshots/50-create-users-script-editing.png)

Editing the script's configuration variables before execution.

![51-create-users-script-logic.png](screenshots/51-create-users-script-logic.png)

The script's core loop — splitting each entry in the name list into first/last name and generating a matching AD username.

![52-create-users-script-ou-creation.png](screenshots/52-create-users-script-ou-creation.png)

The `New-ADOrganizationalUnit` call the script uses to (re)create the target OU with accidental-deletion protection enabled.

![53-bulk-users-created-aduc.png](screenshots/53-bulk-users-created-aduc.png)

The bulk-created accounts appearing in Active Directory Users and Computers after the script finishes running.

### Phase 10 — Joining a Client VM to the Domain

The final phase proves the whole environment actually works end-to-end: a separate client VM is joined to `mydomain.com`, picks up an address from the DHCP scope built earlier (visible as an active lease on the DC), and logs in against the domain.

![54-client-vm-ipconfig-pre-join.png](screenshots/54-client-vm-ipconfig-pre-join.png)

On the client VM, checking the current network configuration before joining it to the domain.

![55-client-vm-ip-details.png](screenshots/55-client-vm-ip-details.png)

Confirming the client VM's IPv4 address and gateway.

![56-computer-name-domain-change.png](screenshots/56-computer-name-domain-change.png)

Opening System Properties → **Computer Name/Domain Changes** on the client to join it to the domain.

![57-domain-join-credentials-prompt.png](screenshots/57-domain-join-credentials-prompt.png)

Windows prompting for domain administrator credentials to authorize the join.

![58-domain-join-credentials-entry.png](screenshots/58-domain-join-credentials-entry.png)

Entering the `mydomain.com` admin credentials to complete the join.

![59-domain-join-success.png](screenshots/59-domain-join-success.png)

**"Welcome to the mydomain.com domain"** — the client has successfully joined.

![60-dhcp-lease-client1.png](screenshots/60-dhcp-lease-client1.png)

Back on the DC, the DHCP console showing `CLIENT1` with an active lease (`172.16.0.100`) — confirming the DHCP scope built earlier is correctly serving the newly joined client.

![61-whoami-test-command.png](screenshots/61-whoami-test-command.png)

Verifying the joined client from the command line.

![62-final-verification.png](screenshots/62-final-verification.png)

Final verification of the domain login on the client machine, closing out the build.

## Key Takeaways

- Stood up a Windows Server domain controller and forest from scratch, including networking, DNS, and functional level decisions.
- Configured NAT and DHCP so an isolated internal network could route out and self-serve IP configuration to clients.
- Structured Active Directory with a dedicated admin OU rather than using default containers.
- Used PowerShell to bulk-provision realistic test accounts instead of creating them by hand.
- Verified the build end-to-end by joining a client VM to the domain and confirming its DHCP lease.
