# SOC Monitoring Project using Splunk

A Security Operations Center (SOC) monitoring project built using Splunk to detect suspicious Windows security events and visualize alerts through a dashboard.

## Tools Used
- Splunk Cloud
- Windows Event Logs
- Splunk SPL (Search Processing Language)

## Detection Rules

| Rule | Detection | Description |
| --- | --- | --- |
| Rule-1 | Failed Logons | Detects multiple failed login attempts |
| Rule-2 | RDP Logons | Detects Remote Desktop logon activity |
| Rule-3 | Event ID 4720 | Detects new user account creation |
| Rule-4 | Group Administration | Detects local group membership changes |
| Rule-5 | PowerShell Process | Detects PowerShell process execution |

## Dashboard
The SOC dashboard shows alerts by rule and recent alerts for the last 24 hours.

## Repository Structure
- `rules/` - SPL queries for all 5 detection rules
- `dashboard/` - Splunk dashboard XML

## Skills Learned
- Log analysis and correlation
- Writing Splunk SPL queries
- Creating scheduled alerts
- Building SOC dashboards
