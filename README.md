# Windows RDP Security Lab

![Status](https://img.shields.io/badge/Project-Completed-success)
![Windows](https://img.shields.io/badge/Platform-Windows-0078D4)
![RDP](https://img.shields.io/badge/Focus-Remote%20Desktop%20Security-2F6FED)

A completed Windows security lab in which I configured and hardened Remote Desktop access using Network Level Authentication, restricted user access, firewall controls and auditing.

> **Status:** Completed and validated. This repository documents work already performed in a private lab. Real computer names, users, addresses, credentials and event records have been generalized.

## Objectives completed

- Enabled Remote Desktop on the target Windows system
- Required Network Level Authentication
- Restricted RDP access to approved users and groups
- Configured Windows Firewall rules for remote access
- Tested successful and denied connections
- Reviewed Remote Desktop and security event logs
- Validated session and listener status
- Documented hardening and troubleshooting findings

## Implementation summary

1. Enabled Remote Desktop on the lab endpoint.
2. Confirmed that Network Level Authentication was required.
3. Added an approved test group to the Remote Desktop Users group.
4. Removed unnecessary access and tested least-privilege membership.
5. Enabled only the required Windows Firewall rules.
6. Tested connections from an authorized source device.
7. Tested denied access using an unauthorized account.
8. Reviewed event logs for successful and failed sign-ins.
9. Confirmed that the Remote Desktop listener and service were operational.

## Repairs and remediation performed

The first connection tests did not allow the intended user to open a remote session. I corrected the approved group membership, reviewed the endpoint service and listener state, corrected the active firewall profile and rechecked the remote sign-in restrictions. I then repeated both successful and denied connection tests and reviewed the related Windows events to confirm the final result.

## Validation commands

```powershell
Get-Service TermService
Get-NetFirewallRule -DisplayGroup "Remote Desktop"
Get-LocalGroupMember "Remote Desktop Users"
Get-CimInstance Win32_TerminalServiceSetting -Namespace root\cimv2\terminalservices
qwinsta
```

```cmd
netstat -ano | findstr :3389
```

## Outcome

Remote Desktop access was available only to the approved accounts and was protected by Network Level Authentication and scoped firewall rules. Successful and failed connection attempts could be traced through Windows event logs.

## Findings

- Enabling Remote Desktop was only one part of the configuration; group membership, user rights, firewall rules, NLA and service state all affected access.
- Network Level Authentication reduced exposure by requiring authentication before a full remote session was created.
- Membership in the local Administrators group could grant broader access than intended, so testing with purpose-built groups provided clearer least-privilege validation.
- A listening TCP port confirmed service availability but did not prove that the user had logon rights.
- Security and Terminal Services logs provided more useful evidence than the generic connection error shown to the client.
- Restricting the source network and avoiding direct internet exposure were more important protections than changing the default port alone.

## Skills demonstrated

- Remote Desktop configuration
- Network Level Authentication
- Windows Firewall management
- Local group and user-right administration
- Remote session validation
- Windows security log analysis
- Least-privilege access testing
- Technical documentation

## Security notes

- No credentials, public addresses or real event records are included.
- The lab did not expose RDP directly to the public internet.
- All identifiers are generalized.

**This was tested by me to be working. User experience may vary.**

## Author

**Dewald Pretorius** — L2 IT Support Engineer
