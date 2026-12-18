# Lab setup and collection

[Overview](README.md) · [AD build and test evidence](active-directory.md) · [Detections](detections.md)

![VMware lab network](assets/architecture.svg)

## Machine inventory

| VM or host | Name in Splunk | VMnet1 address | Role |
|---|---|---|---|
| SOC-DC01 | `WIN-2FA6B2O0J3R` | 192.168.87.128 | Windows Server 2022, AD DS and DNS |
| Windows-Client01 | `windows11client` | 192.168.87.129 | Domain workstation running Windows 11 |
| Windows host | Splunk Enterprise | 192.168.87.1 | Receiver on TCP 9999 and Splunk Web on localhost port 8000 |

I used a host-only VMware network. The VM display names differ from the indexed Windows hostnames. For the directory setup, department access tests and workstation policy, see the [class lab checklist](active-directory.md).

## Event collection

On the host I used the `soc_lab` index and TCP 9999 receiver. These example settings reflect the two Universal Forwarders in this lab. Adapt addresses and merge with existing settings in `etc\system\local` under the forwarder installation.

**inputs.conf on both Windows guests**

```ini
[WinEventLog://Security]
disabled = 0
index = soc_lab

[WinEventLog://System]
disabled = 0
index = soc_lab

[WinEventLog://Application]
disabled = 0
index = soc_lab
```

**Additional inputs.conf entries on the domain controller**

```ini
[WinEventLog://Directory Service]
disabled = 0
index = soc_lab

[WinEventLog://DNS Server]
disabled = 0
index = soc_lab
```

**outputs.conf on both guests**

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 192.168.87.1:9999
```

## Checking arrival times

I [tested receiver connectivity](assets/ad/receiver.png), then checked when Splunk last indexed an event from each machine.

```spl
index=soc_lab earliest=0 latest=+2d
| stats max(_indextime) AS Last_Received by host
| eval Minutes_Ago=round((now()-Last_Received)/60,1)
| convert ctime(Last_Received)
```

The future upper bound accommodates the clock offset observed in this lab. I compared the clocks using [Windows Time tools](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings). For individual channels I also checked the [source table](assets/source-activity.png).

## Dashboard and alerts

1. Create a Dashboard Studio dashboard and open its source editor. Copy the contents of [dashboard.json](dashboard.json), apply and save.
2. For another lab, replace the index, host values and expected channel list in the JSON and searches. Verify how the local Windows event fields map to account, member and source address.
3. Check each host separately, then select both. The account input applies to the Authentication tab.
4. Save the [three searches](detections.md) separately as [scheduled alerts](https://help.splunk.com/en/splunk-enterprise/alert-and-respond/alerting-manual/10.6/create-alerts/create-scheduled-alerts). Use historical relative ranges, a 24-hour retention period for triggered records and the specified cron schedules. Splunk displayed a [trial expiry warning](assets/09_Alert_Save_Confirmation.png).
