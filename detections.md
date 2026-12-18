# Splunk detection searches

[Overview](README.md) · [Active Directory evidence](active-directory.md) · [Setup](setup.md)

I saved three private alerts in Search & Reporting. Each uses **Number of Results greater than 0** and **Add to Triggered Alerts**. The settings below are a rebuild guide. The scheduler screenshot confirms successful runs. I did not verify an end-to-end alert firing.

## 1 · Potential brute force

```spl
index=soc_lab source="WinEventLog:Security" EventCode=4625
| eval Username=mvindex(Account_Name,-1)
| where Username!="-" AND Source_Network_Address!="-"
| stats count AS Failed_Attempts by host Username Source_Network_Address
| where Failed_Attempts>=5
```

Run every minute (`* * * * *`) over the preceding five minutes. Use high severity and trigger for each result. [Suppress repeats for five minutes](assets/08_Brute_Force_Alert_Configuration.png) by `host,Username,Source_Network_Address`. A count of five across an entire day can fall below this threshold in every five-minute window. Events without a usable source or account need separate review.

### Synthetic threshold check

```spl
| makeresults count=6
| streamstats count AS attempt
| eval _time=now()-((6-attempt)*30)
| eval Username="rahul-employee", host="windows11client", Source_IP="192.168.87.129", EventCode=4625
| sort 0 _time
| streamstats time_window=5m count AS Failed_Attempts by host Username Source_IP
| where Failed_Attempts>=5
| table _time host Username Source_IP EventCode Failed_Attempts
```

The [test output](assets/04_Simulated_Brute_Force_Detection.png) shows counts of five and six. Sorting by time resolved the rolling-window error. The test rows existed only inside this search.

## 2 · Privileged group modification

```spl
index=soc_lab source="WinEventLog:Security"
EventCode IN (4728,4732,4756)
Group_Name IN ("Administrators","Domain Admins","Enterprise Admins","Schema Admins")
| eval Added_By=mvindex(Account_Name,0)
| eval Member_Added=mvindex(Account_Name,1)
| table _time host EventCode Added_By Member_Added Group_Name
```

Run every five minutes (`*/5 * * * *`) over the preceding five minutes. Use high severity without suppression. This covers **additions** to the four named groups. Review the member SID when the name is a dash, then compare with approved changes. See [Microsoft’s security group auditing reference](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-security-group-management).

## 3 · Log forwarding interruption

```spl
index=soc_lab earliest=0 latest=+2d _index_earliest=-15m
| eval host=lower(host)
| stats count AS Events by host
| append [
    | makeresults
    | eval host=split("windows11client,win-2fa6b2o0j3r",",")
    | mvexpand host
    | eval Events=0
]
| stats sum(Events) AS Events by host
| where Events=0
| eval Status="No logs received for 15 minutes"
| table host Events Status
```

Run every five minutes (`*/5 * * * *`). Use medium severity and suppress repeats per host for 30 minutes. The expected host list keeps a silent machine visible. The wide event-time range accommodated the lab clock issue while the [index-time filter](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/10.6/time-format-variables-and-modifiers/time-modifiers) checks recent arrivals. A powered-off VM also qualifies. One active channel can hide another channel’s interruption.

## Execution check

```spl
index=_internal sourcetype=scheduler earliest=-30m savedsearch_name="AD - *"
| stats latest(_time) AS Last_Run latest(status) AS Status by savedsearch_name
| convert ctime(Last_Run)
| rename savedsearch_name AS Alert_Name
```

![Last recorded run for each of the three searches](assets/14_Alert_Execution_Verification.png)

All three latest statuses were `success` at 23:15 IST on 17 December 2026. For a firing check, look for a corresponding entry under Triggered Alerts and inspect its results.
