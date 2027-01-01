<h1 align="center">🛡️ Microsoft Sentinel Training Lab</h1>

<p align="center">
  Hands-on practice with Microsoft Sentinel in the Microsoft Defender portal<br>
  <b>Workspace:</b> <code>sentinel-training-lab1</code>
</p>

---

## 📌 Overview

| Area | What I did |
|---|---|
| 🔌 Data connectors | Connected 3 Microsoft data sources |
| 🔍 Advanced hunting | Explored log tables with KQL |
| 🚨 Incident review | Reviewed 2 AWS-related incidents |
| ⚙️ Detection | Configured a custom scheduled rule |

---

## 🔌 1. Data connectors

Connected **Azure Activity**, **Microsoft Entra ID** and **Microsoft 365 Insider Risk Management**.

<p align="center">
  <img src="pictures/data connectors.png" alt="Data connectors" width="600">
</p>

---

## 🔍 2. Advanced hunting

Explored log tables with KQL, for example:

```kusto
OfficeActivity
| take 10
```

<p align="center">
  <img src="pictures/advance hunting.png" alt="Advanced hunting" width="600">
</p>

---

## 🚨 3. Incident review

Reviewed the incident queue, which showed two AWS-related incidents (one **Medium**, one **Low** severity).

<p align="center">
  <img src="pictures/incidents.png" alt="Incidents" width="600">
</p>

---

## ⚙️ 4. Custom detection rule

**Detect multiple suspicious sign-ins:** flags a user with sign-in activity from more than two countries within one hour, which may indicate account compromise or credential sharing.

```kusto
SigninLogs
| where TimeGenerated > ago(1h)
| summarize CountriesCount = dcount(Location), Countries = make_set(Location) by UserPrincipalName
| where CountriesCount > 2
```

| Setting | Value |
|---|---|
| Severity | Medium |
| Run every | 1 hour |
| Lookback | 1 hour |
| Alert grouping | Single alert for all events |
| Other settings | Default |

<p align="center">
  <img src="pictures/customrule.png" alt="Rule details" width="420">
</p>

<p align="center">
  <img src="pictures/customrule1.png" alt="Rule query" width="600">
</p>

<p align="center">
  <img src="pictures/customrule2.png" alt="Rule query" width="600">
</p>

<p align="center">
  <img src="pictures/customrule3.png" alt="Rule query" width="600">
</p>
---

## 🎓 What I learned

- **Data connectors:** how to connect data sources and bring their logs into Sentinel
- **Threat intelligence:** the basics of using threat indicators in detection and investigation
- **Detection:** how to create custom rules to detect suspicious activity
- **Incident handling:** how an incident is triggered and how to work through it

> This lab helped me understand the flow from collecting data to detecting and investigating a threat, all in one portal.
