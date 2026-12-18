# Active Directory lab · From domain setup to audit evidence

[Overview](README.md) · [Collection setup](setup.md) · [Splunk detections](detections.md)

I used a Windows Server 2022 domain controller and a Windows 11 workstation to test how department membership affects file access and policy. Then I traced a workstation process from Windows auditing to Splunk.

## What I built and verified

| Lab task | What I checked | Original screenshots |
|---|---|---|
| 01 · Domain services | Reviewed the first domain controller for `soclab.test`, NetBIOS `SOCLAB`, DNS and Global Catalog. Both functional levels were Windows Server 2016. | [Promotion summary](assets/ad/forest.png) |
| 02 · Department structure | Organized HR, Finance and IT into organizational units (OUs). Selected Ali in HR group properties. | [Users and Computers](assets/ad/hr-group.png) |
| 03 · Domain logon | Ran `whoami` on the client and got `soclab\ali-employee`. | [Signed-in identity](assets/ad/domain-login.png) |
| 04 · Group membership | Traced additions of Rahul to IT-Employees and Ahmed to Finance-Employees in Windows event 4728. | [Membership events](assets/ad/members.png) |
| 05 · HR documents | Compared share-level Read for Everyone with the HR-Employees NTFS read and execute entry. These views alone cannot establish exclusive HR access. | [Share](assets/ad/hr-share.png) · [NTFS](assets/ad/hr-ntfs.png) |
| 06 · Finance documents | Reviewed `Budget.txt` permissions and saw Windows reject a network save. | [File permissions](assets/ad/finance-permissions.png) · [Denied save](assets/ad/write-denied.png) |
| 07 · Department policies | Checked the HR Control Panel policy link. Compared Rahul’s applied wallpaper policy with Ahmed’s Finance session, which listed no applied user GPOs. | [HR link](assets/ad/hr-policy.png) · [IT result](assets/ad/it-policy.png) · [Finance result](assets/ad/finance-policy.png) |
| 08 · Network analysis | Inspected DNS service discovery for LDAP on port 389, Kerberos requests and replies, and an SMB2 access denial. | [DNS](assets/ad/dns.png) · [Kerberos](assets/ad/kerberos.png) · [SMB2](assets/ad/smb.png) |
| 09 · Workstation auditing | Checked the policy link, identified missing audit settings and verified 14 active subcategories after refreshing computer policy. | [Scope](assets/ad/scope.png) · [Before](assets/ad/before.png) · [After](assets/ad/after.png) |
| 10 · Process lifecycle | Matched the Notepad start and exit by process ID, account and time. | [Creation](assets/ad/start.png) · [Termination](assets/ad/exit.png) |
| 11 · Command-line visibility | Enabled command-line logging and checked a separate Notepad launch in Splunk. | [Policy](assets/ad/command-policy.png) · [Indexed event](assets/ad/command-event.png) |
| 12 · Forwarding | Checked TCP 9999 from the client and verified five server channels and three workstation channels in Splunk. | [Connection](assets/ad/receiver.png) · [Channels](assets/source-activity.png) |

## Department access tests

![HR-Employees group with Ali selected and department OUs visible](assets/ad/hr-group.png)

I used a different test account for each department. The OU determined where I checked user policy. The group was the identity I looked for on file permissions.

| Department | Test account | Group | Check |
|---|---|---|---|
| HR | `ali-employee` | HR-Employees | Domain identity and HR folder access settings |
| Finance | `ahmed-employee` | Finance-Employees | Finance policy scope and Budget.txt permissions |
| IT | `rahul-employee` | IT-Employees | Applied wallpaper policy and process auditing |

On the Finance file, the group had read and execute access and Ali had an individual Modify entry. The client screenshot records a denied save but does not identify the signed-in user. I would record `whoami` in the same session before attributing that result to a particular account.

![Windows denied the attempt to save Budget.txt to the Finance share](assets/ad/write-denied.png)

## Why audit settings disappeared after a policy refresh

After I restored the local audit settings and refreshed computer policy, only Process Creation remained active. The policy editor showed just Detailed Tracking configured. I checked the scope of `SOC-Audit-Policy` and found its Workstations link enabled and the domain link disabled.

![Workstations policy scope in Group Policy Management](assets/ad/scope.png)

I configured the missing subcategories in Group Policy and added Process Termination. I ran these commands in an elevated command prompt on the workstation.

```bat
gpresult /r /scope computer
gpupdate /target:computer /force
auditpol /get /category:* | findstr /i "Success Failure"
```

![Client policy refresh and effective audit subcategories](assets/ad/after.png)

The client reported **14 active subcategories**. Four recorded both outcomes and ten recorded successes.

- **Success and failure** — System Integrity, Other System Events, Logon and Network Policy Server.
- **Success** — Security State Change, Logoff, Account Lockout, Special Logon, Process Creation, Process Termination, Audit Policy Change, Authentication Policy Change, Security Group Management and User Account Management.

## Following one process

On 17 December, the workstation recorded Notepad starting at **11:01:42** and exiting at **11:01:55**. Both records referenced process `0x2180` and the Rahul test account. The exit status was `0x0`. The creation event had an empty command line.

![Notepad process creation with an empty command line](assets/ad/start.png)

![Event 4689 with the matching process ID and exit status](assets/ad/exit.png)

After enabling command-line capture, I checked a separate event for process `0x2388`. Splunk showed Notepad opening `C:\Users\Public\report.txt` from `cmd.exe`. The event establishes the launch arguments. It cannot show whether the user changed the file.

![Splunk event showing Notepad and the report file argument](assets/ad/command-event.png)

[Continue to the detections](detections.md)
