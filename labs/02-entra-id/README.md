# Lab 02: Understand Microsoft Entra ID

**Module:** Understand Microsoft Entra ID
**Learning path:** AZ-104: Manage identities and governance in Azure
**Date started:** 17 November 2026
**Date completed:** [your date]
**Status:** Complete (theory only, no hands-on)

## Goal
Understand what Microsoft Entra ID does, how it differs from AD DS, what the P1 and P2 plans add, and how the three ways of running AD-dependent apps in Azure compare.

## What I did
- Read all 8 units of the module.
- Wrote plain-language notes on each topic below.

## Key takeaways

**Tenants**
- A tenant is one separate Entra ID directory. Microsoft keeps tenants isolated from each other.
- Each Azure subscription belongs to exactly one tenant. RBAC permissions can only be granted to users, groups, and apps in that tenant.
- You can create extra tenants to test changes without affecting the real one.

**Applications and service principals**
- The application object is the definition of an app, written once.
- The service principal is the instance of that app in one tenant. Entra ID creates it automatically when the app is registered there.
- Separating the two lets one app run in many tenants with separate permissions.

**AD DS vs Microsoft Entra ID**
- AD DS is a hierarchical directory based on the X.500 structure, a tree of OUs. Entra ID is flat.
- AD DS authenticates mainly with Kerberos. Entra ID uses SAML, WS-Federation, and OpenID Connect for sign-in, and OAuth 2.0 for authorization.
- AD DS runs on servers you manage. Entra ID is a cloud service built for the internet.

**One identity for Microsoft cloud**
- A single Entra ID tenant covers Microsoft 365, Azure, Dynamics 365, and Intune.
- Entra authentication can be turned on for Azure Web Apps from the Authentication/Authorization blade. The tenant you choose decides who can sign in.
- Deployment slots can have different authentication settings.

**SSPR with writeback**
- Users reset their own passwords in the cloud.
- With writeback, the new password is written back to on-premises AD DS.
- The password must follow the on-premises AD DS policy.

**Running AD-dependent apps in Azure**
- **VPN:** logins travel back to the office. The office stays the single source of truth, but every login depends on the connection.
- **Replica domain controllers in Azure:** logins are handled locally in Azure, and replication crosses the VPN. You have to run and patch the extra servers.
- **Entra Domain Services:** Microsoft runs domain joining, Group Policy, and Kerberos for you, with no domain controllers to manage. It needs an Entra ID P1 or P2 license.

**Entra Domain Services limits**
- Only the base computer object is supported, and you can't extend the schema.
- OUs are flat. Nested OUs aren't supported.
- There's one built-in GPO, covering computers and users.
- You can't target OUs with built-in GPOs, and WMI and security-group filtering aren't available.
- Nested OUs flatten when migrated. Users and groups still sync and log in, but OU-targeted policy doesn't carry over. Replace it with group-based controls.

**Entra ID P1**
- Self-service group management
- Advanced security reports and alerts
- Multifactor authentication
- Microsoft Identity Manager (MIM) CAL licensing
- Enterprise SLA of 99.9%
- Password reset with writeback
- Cloud App Discovery
- Conditional access based on device, group, or location
- Microsoft Entra Connect Health

**Entra ID P2 (adds to P1)**
- Microsoft Entra ID Protection
- Microsoft Entra Privileged Identity Management (PIM)

## Problems I hit
None in this module.