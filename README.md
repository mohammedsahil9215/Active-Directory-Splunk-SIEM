# Active Directory Security Monitoring with Splunk SIEM

[13-page project overview](docs/project-overview.pdf) · [17-page technical guide](docs/project-guide.pdf)

**2 Windows hosts · 8 event channels · 11 dashboard panels · 3 scheduled searches**

[Active Directory lab · 12 steps and 22 original screenshots](active-directory.md) · [Detection searches](detections.md) · [Setup](setup.md)

I built a VMware lab to answer three questions. Which accounts failed to sign in? Who added a member to an administrator group? Would I notice if a machine stopped sending logs?

The most useful finding came from troubleshooting the last question. My dashboard showed recent event times while Splunk had received no new data for over eight hours. Comparing event time with index time exposed the gap.

![Domain controller and workstation sending logs to Splunk](assets/architecture.svg)

## Active Directory class lab

I built the `soclab.test` domain, organized HR, Finance and IT users, compared network share and NTFS permissions, and checked which policies applied on Windows 11. When computer policy removed most local audit settings, I corrected the workstation policy and verified 14 active audit subcategories.

![Workstations policy link and domain organizational units](assets/ad/scope.png)

[Explore the AD screenshots and test results](active-directory.md) · [Dashboard Studio JSON](dashboard.json)

## Investigation notes

### 01 · Distinguishing Windows logons from user activity

In one capture, the domain controller recorded 1,539 successful and 12 failed logons. The workstation recorded 285 successful and 6 failed logons. These 1,842 events include network activity. A single account can generate many events.

![Windows authentication results by host and event code](assets/01_Authentication_Overview.png)

I examined a failed interactive logon for `rahul-employee` on the workstation. The source was loopback and the failure reason allowed either an unknown username or a bad password. The domain controller also logged successful Kerberos network logons for that account. The different logon types and the clock issue made it unsafe to attribute those events to a single person or claim account compromise.

[Failure details](assets/02_Failed_Login_Investigation.png) · [Successful network logons](assets/03_Successful_Login_Investigation.png)

### 02 · Testing a repeated-failure rule

I generated six **synthetic** 4625 events in Splunk, 30 seconds apart. The rolling five-minute search returned the fifth and sixth events. This tested the threshold logic. The scheduled alert runs separately against indexed Windows events.

![Two rows matching the simulated threshold](assets/04_Simulated_Brute_Force_Detection.png)

### 03 · Reviewing administrator group changes and process launches

The [privileged group search](assets/05_Privileged_Group_Monitoring.png) returned three additions. Two on the domain controller were four milliseconds apart and showed `ANONYMOUS LOGON` as the actor. I would check domain setup records, member SIDs and authorized changes before assigning intent. The dashboard falls back to the member SID when the account name is missing.

The [process search](assets/06_Process_Creation_Review.png) returned 85 events matching selected utilities with command-line data. Visible examples include a forwarder process launching a command shell. I use the parent process, user and arguments to decide what warrants investigation. The host dashboard also surfaced missing command lines on the DC. A missing field limits attribution.

### 04 · Finding a collection gap

The VMs had previously been about 13 hours ahead of the laptop. I synchronized the laptop to an external source, the DC to the laptop and the workstation to the DC. Changing the time zone alone had left the underlying clock offset in place.

The [source activity table](assets/source-activity.png) showed all eight host/channel pairs. Its two time columns are independent maxima and can refer to different events. I checked the most recent index time per host. After both VMs started, the reported ages dropped from about 530 and 500 minutes to 0.1 and 0.0 minutes.

![Fresh indexing from both hosts](assets/07_Live_Ingestion_Verification.png)

## Dashboard and alert validation

The **Authentication** tab filters by host, time range and account. It shows logon counts, trends, repeated failures and event details. **Host investigation** uses host and time filters for privileged groups, process launches and source activity. The dashboard uses a five-minute refresh delay.

All three searches recorded a successful scheduler status at 23:15 IST on 17 December 2026. **End-to-end alert firing remains untested.** The lab used a Splunk Enterprise trial, which warned that scheduled searches would stop after expiry.

![Three alert searches showing successful scheduler status](assets/14_Alert_Execution_Verification.png)

[Per-result throttling](assets/08_Brute_Force_Alert_Configuration.png) · [Trial license notice](assets/09_Alert_Save_Confirmation.png)

## Scope and reproducibility

Each screenshot is a separate point-in-time capture. Search windows and counts vary. Lab hostnames, private addresses and test identities are retained for correlation. The [setup guide](setup.md) explains which values to adapt. The searches in [detections.md](detections.md) are the lab configurations, with a separate synthetic test. No deployment credentials or live alert actions are included.

