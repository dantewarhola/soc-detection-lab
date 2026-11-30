# SOC Detection Lab Build Guide

*Last updated: Nov 30, 2026*

## Overview

You will build a small Windows domain on your PC and ship its logs to Microsoft Sentinel. Then you'll run safe attack simulations against it, write 8 detections in KQL, and prove each one fires. Plan on 3 to 4 weekends, finishing inside Sentinel's 31-day free trial.

**How the two machines split the work:**

- **PC (lab host):** runs the virtual machines, a domain controller (DC01) and a Windows 11 workstation (WS01). Both send logs to Azure.
- **Laptop (analyst console):** where you work like a SOC analyst. Use it for the Defender portal, writing KQL, editing the GitHub repo, and taking screenshots. Nothing in the lab runs on it, so your daily laptop stays clean.
- **Azure (cloud):** a Log Analytics workspace with Sentinel turned on. Azure Arc and the Azure Monitor Agent (AMA) carry logs from the VMs to it.

```mermaid
flowchart LR
    subgraph PC["PC (lab host) · NAT network 10.10.10.0/24"]
        DC01["DC01<br/>Domain controller, DNS<br/>Security events + Sysmon"]
        WS01["WS01<br/>Windows 11 workstation<br/>Atomic Red Team runs here<br/>Security events + Sysmon"]
    end
    subgraph AZ["Azure (rg-soc-lab) · free trial: 31 days, 10 GB/day"]
        ARC["Azure Arc + AMA<br/>Registers the VMs and<br/>ships logs via 2 DCRs"]
        LAW["Log Analytics workspace<br/>law-soc-lab<br/>SecurityEvent table<br/>Event table (Sysmon)"]
    end
    subgraph LT["Laptop (analyst) · nothing in the lab runs here"]
        DEF["Defender portal<br/>Sentinel: hunting,<br/>rules, incidents"]
        GH["GitHub repo<br/>KQL, writeups,<br/>screenshots"]
    end
    DC01 --> ARC
    WS01 --> ARC
    ARC --> LAW
    LAW --> DEF
    DEF --> GH
```

The VMs only send logs outbound to Azure. You read and act on them from the laptop, so no attack traffic ever touches it.

**What you'll have at the end:**

1. A public GitHub repo with 8 detections mapped to MITRE ATT&CK. Each has its KQL, the Atomic Red Team test that triggered it, and a screenshot of the incident.
2. One tuning writeup showing how you cut a noisy rule's false positives.
3. One investigation report on a chained attack.
4. A résumé bullet and a LinkedIn post.

## Before you start

Check hardware, open the Azure account, and set cost limits before you build anything.

**Hardware check (on the PC):**

| Item | Minimum | Better |
| --- | --- | --- |
| RAM | 16 GB | 32 GB |
| Free disk (SSD) | 150 GB | 250 GB |
| CPU | 4 cores, virtualization enabled in BIOS | 6+ cores |

Check RAM and cores in Task Manager > Performance. If "Virtualization: Disabled" shows there, turn on Intel VT-x or AMD-V (SVM) in the BIOS. With 16 GB, give DC01 3 GB and WS01 4 GB and close other apps while the lab runs.

**Accounts:**

- [X] **Azure for Students:** sign up with your pitt.edu email at azure.microsoft.com/free/students. It gives a USD 100 credit for 12 months with no credit card.
- [X] **GitHub repo:** create a public repo named `soc-detection-lab` (structure in Phase 7).

**Cost guardrails (do these on day one):**

- [ ] Put every Azure resource in one resource group named `rg-soc-lab`. Deleting that group later deletes everything.
- [ ] Sentinel is free for the first 31 days on a new workspace, up to 10 GB a day. A two-VM lab uses a small fraction of that. Write your day-31 date on a calendar.
- [ ] Set a **daily cap** of 1 GB on the Log Analytics workspace (Phase 4, step 3).
- [ ] Create a **budget alert** in Cost Management for USD 10 so you get an email if anything starts charging.

**Safety rules (non-negotiable):**

1. Run attack simulations only inside the lab VMs, never on your host PC, your laptop, a Pitt machine, or anything from DSG.
2. Keep the VMs on an isolated NAT network (Phase 1).
3. Turn off Microsoft Defender only inside WS01, and only while running a test.
4. Take a VM snapshot before each round of tests so you can roll back.
5. Keep anything you publish free of real names, internal hostnames, IPs, and Azure subscription IDs. Blur those in screenshots.

## Phase 1: Hypervisor and lab network (PC, about 1 hour)

Install VirtualBox and create one isolated network that both VMs share. VirtualBox is free and works on Windows 11 Home and Pro.

1. Download and install **Oracle VirtualBox 7.x** from virtualbox.org, plus the matching Extension Pack.
2. If VMs run very slowly later (a green turtle icon in the VM status bar), Hyper-V features are competing with VirtualBox. Turn off Windows Features > "Virtual Machine Platform" and "Windows Hypervisor Platform," then reboot.
3. Download two evaluation ISOs from the **Microsoft Evaluation Center** (free, no license key):
   - Windows Server 2022, 180-day evaluation
   - Windows 11 Enterprise, 90-day evaluation
4. If your old Windows Server 2019 / AD lab still exists, you can reuse it as DC01 and skip to Phase 2, step 6.
5. Create the lab network: in VirtualBox go to **File > Tools > Network Manager > NAT Networks > Create**.
   - Name: `LabNet`
   - IPv4 prefix: `10.10.10.0/24`
   - Uncheck **Enable DHCP**. You'll give both VMs fixed addresses.
6. Why a NAT Network: the VMs can reach the internet (Azure needs this), but nothing on your home network can reach them, and they can only talk to each other.

**Checkpoint:** VirtualBox shows `LabNet` under NAT Networks, and both ISOs are downloaded.

## Phase 2: Domain controller and workstation (PC, about 3 hours)

Build a one-domain network, `lab.local`, with a domain controller and one joined Windows 11 workstation.

**Addresses used in this guide:**

| VM | Role | IP | DNS server | RAM / CPU / disk |
| --- | --- | --- | --- | --- |
| DC01 | Domain controller + DNS | 10.10.10.10 | 127.0.0.1 | 3–4 GB / 2 / 60 GB |
| WS01 | Windows 11 workstation (the "victim") | 10.10.10.20 | 10.10.10.10 | 4–6 GB / 2 / 64 GB |

The default gateway for both is `10.10.10.1`, the VirtualBox NAT router.

**Build DC01:**

1. VirtualBox > **New**. Name `DC01`, pick the Server 2022 ISO, type Windows 2022 (64-bit). Check **Skip Unattended Installation** so you control the install.
2. Settings > Network > Adapter 1: **NAT Network**, `LabNet`.
3. Install Windows and choose **Standard Evaluation (Desktop Experience)**.
4. Set the static IP: Settings > Network & Internet > Ethernet > IP assignment > Manual, using the table above.
5. Open PowerShell as Administrator and run:

   ```powershell
   Rename-Computer -NewName DC01 -Restart
   ```

6. After the reboot, promote it to a domain controller:

   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   Install-ADDSForest -DomainName "lab.local" -InstallDns
   ```

   Set a recovery (DSRM) password when asked. It reboots on its own.

7. Log in as `LAB\Administrator` and let DNS reach the internet so Azure Arc works later:

   ```powershell
   Add-DnsServerForwarder -IPAddress 1.1.1.1, 8.8.8.8
   ```

8. Create an OU and test users:

   ```powershell
   New-ADOrganizationalUnit -Name "LabUsers"
   $pw = Read-Host -AsSecureString "Password"
   New-ADUser -Name "Jane Doe" -SamAccountName jdoe -Path "OU=LabUsers,DC=lab,DC=local" -AccountPassword $pw -Enabled $true
   New-ADUser -Name "Sam Smith" -SamAccountName ssmith -Path "OU=LabUsers,DC=lab,DC=local" -AccountPassword $pw -Enabled $true
   New-ADUser -Name "IT Admin" -SamAccountName itadmin -Path "OU=LabUsers,DC=lab,DC=local" -AccountPassword $pw -Enabled $true
   Add-ADGroupMember "Domain Admins" itadmin
   ```

**Build WS01:**

1. VirtualBox > **New**. Name `WS01`, pick the Windows 11 ISO, type Windows 11 (64-bit). This turns on the TPM 2.0 and Secure Boot that Windows 11 needs.
2. Network: **NAT Network**, `LabNet`. Install Windows 11 Enterprise with a local account.
3. Set the static IP from the table, with DNS pointing at DC01 (`10.10.10.10`).
4. Test that it can see the domain: `nslookup lab.local` should answer from 10.10.10.10.
5. Rename and join the domain in one step (PowerShell as Administrator):

   ```powershell
   Add-Computer -DomainName lab.local -NewName WS01 -Credential LAB\Administrator -Restart
   ```

6. Log in as `LAB\jdoe` once to create the user profile.

**Checkpoint:** on DC01, `Get-ADComputer WS01` returns the workstation. Take a VirtualBox snapshot of both VMs named `01-domain-built`.

## Phase 3: Endpoint telemetry (PC, about 2 hours)

Windows logs very little by default. Turn on the audit events your detections need with one Group Policy, then add Sysmon for deeper process and registry detail.

**Create the audit GPO (on DC01):**

1. Open **Group Policy Management** > right-click `lab.local` > **Create a GPO in this domain, and Link it here**. Name it `Lab Audit Policy`.
2. Edit it. Under **Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies**, set:

   | Category | Subcategory | Audit | Gives you |
   | --- | --- | --- | --- |
   | Account Logon | Credential Validation | Success, Failure | 4776 |
   | Account Logon | Kerberos Authentication Service | Success, Failure | 4768, 4771 |
   | Account Management | User Account Management | Success, Failure | 4720 (account created) |
   | Account Management | Security Group Management | Success | 4728, 4732 (added to group) |
   | Detailed Tracking | Process Creation | Success | 4688 (process started) |
   | Logon/Logoff | Logon | Success, Failure | 4624, 4625 |
   | Logon/Logoff | Special Logon | Success | 4672 |
   | Object Access | Other Object Access Events | Success | 4698 (scheduled task created) |
   | Policy Change | Audit Policy Change | Success | 4719 |

3. Under **Security Settings > Local Policies > Security Options**, enable **Audit: Force audit policy subcategory settings to override audit policy category settings**.
4. Under **Administrative Templates > System > Audit Process Creation**, enable **Include command line in process creation events**. Without this, 4688 events have no command line and half your detections go blind.
5. Under **Administrative Templates > Windows Components > Windows PowerShell**, enable **Turn on PowerShell Script Block Logging** (Event 4104).
6. On WS01 and DC01, run `gpupdate /force`. Confirm with `auditpol /get /category:*`.

Event 1102 (security log cleared) is always logged, so it needs no setting.

**Install Sysmon (on both VMs):**

1. Download **Sysmon** from Microsoft Sysinternals and unzip it to `C:\Tools\Sysmon`.
2. Download a config. Use `sysmonconfig.xml` from **olafhartong/sysmon-modular** on GitHub. It logs process access to `lsass.exe` (Event ID 10), which detection 4 needs.
3. Install it from an Administrator PowerShell:

   ```powershell
   cd C:\Tools\Sysmon
   .\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
   ```

4. Check it: Event Viewer > Applications and Services Logs > Microsoft > Windows > **Sysmon > Operational** should be filling with events.

**Sysmon events you'll use:**

| Event ID | What it records |
| --- | --- |
| 1 | Process creation, with full command line and parent process |
| 3 | Network connection |
| 10 | One process opening another (for example, something touching lsass.exe) |
| 11 | File created |
| 13 | Registry value set |

**Checkpoint:** on WS01, run `whoami /all`. You should see a matching 4688 in the Security log and a Sysmon Event ID 1, both showing the command line. Snapshot both VMs as `02-telemetry-on`.

## Phase 4: Sentinel and log ingestion (laptop + VMs, about 3 hours)

Create the workspace, turn on Sentinel, connect both VMs through Azure Arc, and confirm logs arrive. Do the Azure portal steps from your laptop.

**Note on portals:** Microsoft is moving Sentinel out of the Azure portal and into the **Microsoft Defender portal** (security.microsoft.com). The Azure portal version stops being supported after March 31, 2027, and the Defender portal works without any extra Defender license. Use the Azure portal for setup (workspace, Arc, data collection rules) and the Defender portal for hunting, rules, and incidents. Those are the screenshots employers will recognize.

**Create the workspace and turn on Sentinel:**

1. Activate **Azure for Students**, then in the Azure portal create resource group `rg-soc-lab` in **East US**. Use that region for everything below.
2. Create a **Log Analytics workspace** named `law-soc-lab` in that group.
3. Set the cost guardrail: workspace > **Usage and estimated costs > Daily cap** > On, **1 GB/day**.
4. Search for **Microsoft Sentinel** > **Create** > pick `law-soc-lab` > **Add**. You should see a banner saying the free trial is active.
5. Open the Defender portal and follow its prompt to connect `law-soc-lab` as your primary Sentinel workspace.
6. Cost Management > **Budgets** > create a USD 10 monthly budget with an email alert.

**Connect the VMs with Azure Arc:**

1. Azure portal > **Azure Arc > Machines > Add/Create > Add a single server > Generate script**. Pick `rg-soc-lab`, East US, OS Windows, connectivity **Public endpoint**. Download `OnboardingScript.ps1`.
2. Copy the script to DC01 and WS01 (drag-and-drop with VirtualBox Guest Additions, or download it inside the VM).
3. Run it in an Administrator PowerShell on each VM and complete the sign-in prompt:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   .\OnboardingScript.ps1
   ```

4. If it errors about resource providers, go to Subscription > **Resource providers** and register `Microsoft.HybridCompute`, `Microsoft.GuestConfiguration`, and `Microsoft.HybridConnectivity`, then run it again.
5. Both machines should show **Connected** under Azure Arc > Machines.

**Send Windows Security events (into the `SecurityEvent` table):**

1. Sentinel > **Content hub** > install the **Windows Security Events** solution.
2. **Data connectors** > **Windows Security Events via AMA** > Open connector page > **+ Create data collection rule**.
3. Name it `dcr-security-events`. Under Resources, select both Arc machines. Under Collect, choose **All Security Events** (a two-VM lab is tiny).
4. Create it. This also installs the Azure Monitor Agent on both machines.

**Send Sysmon and PowerShell logs (into the `Event` table):**

1. Azure portal > **Monitor > Data Collection Rules > Create**. Name `dcr-sysmon`, platform Windows, group `rg-soc-lab`.
2. Resources: add both Arc machines.
3. Data source: **Windows Event Logs > Custom**, and add these two XPath queries:

   ```
   Microsoft-Windows-Sysmon/Operational!*
   Microsoft-Windows-PowerShell/Operational!*[System[(EventID=4104)]]
   ```

4. Destination: **Azure Monitor Logs** > `law-soc-lab`. Create.

**Confirm data is flowing (wait 15–20 minutes first):** run these in the workspace's **Logs** blade or in Defender > **Advanced hunting**.

```kusto
// Both machines checking in
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer

// Security events by type
SecurityEvent
| summarize Count = count() by Computer, EventID
| order by Count desc

// Sysmon events by type
Event
| where Source == "Microsoft-Windows-Sysmon"
| summarize Count = count() by Computer, EventID
```

**Make Sysmon easy to query.** Sysmon fields arrive packed in XML. Save this as a workspace function named `Sysmon` (Logs > Save > **Save as function**) so every later query can use the fields directly:

```kusto
Event
| where Source == "Microsoft-Windows-Sysmon"
| extend d = parse_xml(EventData)
| mv-apply x = d.DataItem.EventData.Data on (
    summarize ed = make_bag(bag_pack(tostring(x['@Name']), tostring(x['#text'])))
  )
| project TimeGenerated, Computer, EventID, ed
| evaluate bag_unpack(ed)
```

Test it with `Sysmon | where EventID == 1 | take 10`. You should see columns like `Image`, `CommandLine`, and `ParentImage`.

**Watch your volume** once a day:

```kusto
Usage
| where TimeGenerated > ago(1d)
| summarize GB = sum(Quantity) / 1024 by DataType
```

**Checkpoint:** all three "flowing" queries return rows for both DC01 and WS01. Screenshot the Heartbeat and Sysmon results for your repo.

## Phase 5: Attack simulation with Atomic Red Team (WS01, about 2 hours)

Atomic Red Team is Red Canary's open-source library of small, scripted tests, each mapped to one ATT&CK technique. Running them on WS01 generates realistic attacker telemetry for your detections to catch. Each test also has a cleanup command.

**Prepare WS01:**

1. Take a snapshot named `03-before-atomics`.
2. Log in as `LAB\itadmin`. Open **Windows Security > Virus & threat protection > Manage settings** and turn off **Tamper Protection**, then **Real-time protection**. Several tests are blocked otherwise. Turn both back on when you finish.
3. Install the framework in an Administrator PowerShell:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
   Install-AtomicRedTeam -getAtomics
   Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
   ```

4. Add `C:\AtomicRedTeam` as a Defender exclusion so the test files survive when real-time protection comes back on.

**Run every technique the same way.** List the tests, pick one that fits Windows, check what it needs, run it, then clean up:

```powershell
Invoke-AtomicTest T1059.001 -ShowDetailsBrief            # list tests
Invoke-AtomicTest T1059.001 -TestNumbers 2 -CheckPrereqs # what's missing?
Invoke-AtomicTest T1059.001 -TestNumbers 2 -GetPrereqs   # fetch it
Invoke-AtomicTest T1059.001 -TestNumbers 2               # run it
Invoke-AtomicTest T1059.001 -TestNumbers 2 -Cleanup      # undo it
```

Test numbers change between versions, so read the `-ShowDetailsBrief` list each time instead of copying numbers from a blog. Invoke-AtomicTest writes an execution log CSV to your temp folder with timestamps. Save it, because it's your evidence of when each test ran.

**The 8 techniques for this lab:**

| # | Technique | ATT&CK | How to generate it |
| --- | --- | --- | --- |
| 1 | Encoded PowerShell | T1059.001 | Atomic test that runs an encoded command |
| 2 | Domain account discovery | T1087.002 | Atomic test using `net group "Domain Admins" /domain` |
| 3 | Registry Run key persistence | T1547.001 | Atomic test that adds a Run key |
| 4 | LSASS memory access | T1003.001 | Atomic test that dumps LSASS (for example, the comsvcs.dll method) |
| 5 | Scheduled task persistence | T1053.005 | Atomic test that uses `schtasks /create` |
| 6 | Local account creation | T1136.001 | Atomic test that runs `net user /add` |
| 7 | Password guessing | T1110.001 | 15 bad passwords against one account (below) |
| 8 | Security log cleared | T1070.001 | Atomic test using `wevtutil cl` (run this one last) |

For #7, run this on WS01 to send 15 bad passwords for `ssmith` to DC01:

```powershell
1..15 | ForEach-Object { net use \\DC01\IPC$ /user:LAB\ssmith "Wrong$_" 2>$null }
```

**Keep a run log** in your repo as you go. Ingestion takes 5–15 minutes, so note the time of each run:

| Date/time | Technique | Test # | Ran OK? | Seen in raw logs? |
| --- | --- | --- | --- | --- |
| | T1059.001 | | | |

**Checkpoint:** for each technique, you can find its raw events by hand in Advanced hunting before writing any rule. If you can't see the activity, no rule will catch it, so fix logging first.

## Phase 6: Detection engineering (laptop, 1–2 weekends)

Turn each technique into a scheduled Sentinel rule, prove it fires, then tune it. Follow the same five steps for each detection, because the documented process is what interviewers ask about.

1. **Hypothesis:** one sentence, such as "An attacker hiding a PowerShell payload will use `-EncodedCommand`."
2. **Hunt:** find the Phase 5 activity in Advanced hunting and write a query that returns it.
3. **Rule:** save the query as a scheduled analytics rule.
4. **Validate:** re-run the Atomic test and confirm an incident appears.
5. **Tune:** let it run for a few days, then cut the false positives without losing the true positive.

**Create a rule (Defender portal > Microsoft Sentinel > Configuration > Analytics > Create > Scheduled query rule):**

- **General:** name it `LAB - <technique>`, set severity, and pick the ATT&CK tactic and technique.
- **Rule logic:** paste the KQL. Under entity mapping, map `Computer` to **Host** and the user column to **Account**, so incidents link to the right machine and person.
- **Schedule:** run every **5 minutes**, look back **10 minutes**, alert when results > 0. (A real SOC would run less often; fast is better for testing.)
- **Incident settings:** leave incident creation on.

**Starter KQL for all 8 detections.** These are working starting points. Run each in Advanced hunting first and adjust field names if your results differ.

**1. Encoded PowerShell (T1059.001)**

```kusto
Sysmon
| where EventID == 1
| where Image endswith @"\powershell.exe" or Image endswith @"\pwsh.exe"
| where CommandLine matches regex @"(?i)\s-(e|ec|en|enc|enco|encod|encode|encoded|encodedcommand)\s"
| project TimeGenerated, Computer, User, ParentImage, CommandLine
```

**2. Domain admin group discovery (T1087.002)**

```kusto
Sysmon
| where EventID == 1
| where Image endswith @"\net.exe" or Image endswith @"\net1.exe"
| where CommandLine has "group" and CommandLine has "/domain"
| project TimeGenerated, Computer, User, ParentImage, CommandLine
```

**3. Registry Run key persistence (T1547.001)**

```kusto
Sysmon
| where EventID == 13
| where TargetObject has @"\CurrentVersion\Run"
| project TimeGenerated, Computer, User, Image, TargetObject, Details
```

**4. LSASS memory access (T1003.001)**

```kusto
Sysmon
| where EventID == 10
| where TargetImage endswith @"\lsass.exe"
| where GrantedAccess in ("0x1010", "0x1410", "0x1438", "0x143a", "0x1fffff")
| where not(SourceImage has_any (@"\MsMpEng.exe", @"\wininit.exe", @"\csrss.exe"))
| project TimeGenerated, Computer, SourceImage, GrantedAccess
```

**5. Scheduled task created from the command line (T1053.005)**

```kusto
Sysmon
| where EventID == 1
| where Image endswith @"\schtasks.exe" and CommandLine has "/create"
| project TimeGenerated, Computer, User, ParentImage, CommandLine
```

**6. Local account created (T1136.001)**

```kusto
SecurityEvent
| where EventID == 4720
| project TimeGenerated, Computer, CreatedBy = SubjectUserName, NewAccount = TargetUserName
```

**7. Password guessing (T1110.001).** Kerberos failures show up as 4771 on the DC and NTLM failures as 4625. Check which one your test produced and keep both in the rule.

```kusto
SecurityEvent
| where EventID in (4625, 4771)
| summarize Failures = count() by TargetUserName, Computer, bin(TimeGenerated, 5m)
| where Failures >= 10
```

**8. Security log cleared (T1070.001)**

```kusto
SecurityEvent
| where EventID == 1102
| project TimeGenerated, Computer, Activity
```

**Track validation in a coverage table** (this becomes the centerpiece of your repo README):

| # | Detection | ATT&CK | Log source | Atomic test | Fired? | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Encoded PowerShell | T1059.001 | Sysmon 1 | | | |
| 2 | Domain admin discovery | T1087.002 | Sysmon 1 | | | |
| 3 | Run key persistence | T1547.001 | Sysmon 13 | | | |
| 4 | LSASS access | T1003.001 | Sysmon 10 | | | |
| 5 | Scheduled task | T1053.005 | Sysmon 1 | | | |
| 6 | Local account created | T1136.001 | Security 4720 | | | |
| 7 | Password guessing | T1110.001 | Security 4625/4771 | | | |
| 8 | Security log cleared | T1070.001 | Security 1102 | | | |

**Tuning writeup (pick one noisy rule).** Rule 3 is the likely candidate, since normal apps like OneDrive and Teams write Run keys when a user logs in. Let it run for a few days, then:

1. Count what fired: `summarize count() by Image` over the rule's query.
2. Exclude the specific known-good programs (exact path plus value name, not a broad wildcard that an attacker could hide under).
3. Re-run the Atomic test to prove the true positive still fires.
4. Record before and after alert counts in `tuning/run-key-tuning.md`.

**Optional stretch, Sigma:** write each rule as a Sigma YAML file too (the vendor-neutral detection format), and convert it with `sigma-cli` and its Kusto backend. Converted output targets Microsoft's standard tables, so expect to adjust names to fit your `Sysmon` function. Having both formats signals you can work in any SIEM.

**Checkpoint:** all 8 rules show a validated incident, and one tuning writeup is done. Screenshot each incident.

## Phase 7: Investigation report and GitHub repo (laptop, 1 weekend)

Run one chained attack, investigate it like a real incident, and publish everything in a clean repo.

**Run the chained scenario.** Restore WS01 to `03-before-atomics`, then run these in order, about 2 minutes apart: discovery (#2) → encoded PowerShell (#1) → Run key (#3) → LSASS access (#4) → log cleared (#8). This mirrors a real intrusion: look around, run a payload, persist, steal credentials, cover tracks.

**Investigate it in the Defender portal**, then write `investigations/scenario-01.md` with these sections:

1. **Summary:** 3 sentences on what happened, on which host, under which account, and how many of the 5 steps you detected.
2. **Timeline:** a table of time, event, source table, and ATT&CK ID, built from your queries.
3. **Detection results:** which rules fired, which didn't, and why.
4. **Gaps and fixes:** what you changed in a rule or in logging afterward.
5. **Response:** what a SOC analyst would do next (isolate the host, reset the account's password, remove the Run key, check other hosts).

A missed step is fine, and arguably better. "Rule 4 missed the first run because Sysmon wasn't logging that access mask, so I fixed the config" is a great interview story.

**Repo structure** (`soc-detection-lab`):

```
soc-detection-lab/
├── README.md                 ← overview, architecture diagram, coverage table
├── lab/
│   ├── setup.md              ← Phases 1–4, condensed
│   ├── audit-policy.md       ← the GPO table
│   └── sysmon-function.kql   ← the Sysmon parser
├── detections/
│   ├── T1059.001-encoded-powershell/
│   │   ├── rule.kql
│   │   ├── rule.yml          ← Sigma (optional)
│   │   └── README.md         ← hypothesis, test used, screenshot, notes
│   └── … one folder per technique
├── tuning/
│   └── run-key-tuning.md
├── investigations/
│   └── scenario-01.md
└── screenshots/
```

**README must-haves**, in this order:

1. A one-line summary with the numbers: "8 detections, 8 validated, 1 tuned, 1 investigation."
2. An architecture diagram (draw.io or Excalidraw, exported as PNG, or reuse the Mermaid diagram above).
3. The coverage table from Phase 6, with each detection linked to its folder.
4. The 2 or 3 best screenshots: an incident, the investigation graph, the hunting query.
5. "What I learned," in 3 bullets.

**Checkpoint:** a stranger could read the README in 60 seconds and know what you built and what it caught. Pin the repo on your GitHub profile.

## Phase 8: Ship it and shut it down (about 2 hours)

Turn the lab into résumé and LinkedIn material, then delete the cloud resources before the free trial ends.

**Résumé entry** (under Personal Projects; replace the brackets with your real results):

> **SOC Detection Lab** | Microsoft Sentinel, KQL, Sysmon, Active Directory, Atomic Red Team
>
> - Built an Active Directory lab streaming Windows Security and Sysmon telemetry to Microsoft Sentinel through Azure Arc and the Azure Monitor Agent.
> - Wrote and validated [8] KQL detections mapped to MITRE ATT&CK, triggering each with Atomic Red Team simulations.
> - Tuned a noisy persistence rule from [X] to [Y] weekly alerts and documented a chained-intrusion investigation.

**LinkedIn post draft** (attach the architecture diagram and one incident screenshot):

> I attacked my own domain controller to see if I could catch myself.
>
> Over the last few weeks I built a SOC detection lab: an Active Directory domain sending logs to Microsoft Sentinel, attacked with Atomic Red Team, and defended with KQL detections I wrote and mapped to MITRE ATT&CK.
>
> Results: [8] detections validated, and [1] missed on the first run. The miss taught me the most: [one sentence on what broke and how you fixed it].
>
> This builds on my summer on the Data & AI security team at DICK'S, where I learned that visibility comes before control. Everything is on GitHub: [link]
>
> #cybersecurity #SOC #detectionengineering #MicrosoftSentinel #KQL

**Shutdown checklist (before day 31):**

- [ ] Export each analytics rule (Analytics > select rule > **Export**) into the repo, and confirm all screenshots are saved.
- [ ] On DC01 and WS01, run `azcmagent disconnect` to unregister them from Arc.
- [ ] Delete resource group `rg-soc-lab`. This removes the workspace, Sentinel, data collection rules, and Arc records in one step.
- [ ] Check Cost Management the next day to confirm USD 0 in new charges.
- [ ] Turn Defender real-time and Tamper Protection back on in WS01.
- [ ] Keep the VMs and snapshots on your PC. You can walk an interviewer through the lab live, and rebuilding the Azure side later takes about an hour.

**Suggested schedule:**

| Weekend | Phases | Done when |
| --- | --- | --- |
| 1 | 1–3 | Domain built and both VMs logging locally |
| 2 | 4–5 | Logs in Sentinel and all 8 techniques run |
| 3 | 6 | 8 rules validated, tuning started |
| 4 | 7–8 | Investigation written, repo public, post live |

## Sources

- [Microsoft Sentinel in the Defender portal](https://learn.microsoft.com/en-gb/azure/sentinel/microsoft-sentinel-defender-portal)
- [Unified SecOps what's new (Azure portal retirement after March 31, 2027)](https://learn.microsoft.com/unified-secops/whats-new)
- [Sentinel free trial details (Microsoft Q&A)](https://learn.microsoft.com/en-us/answers/questions/5646447/how-to-setup-sentinel)
- [Connect Windows hosts with the Windows Security Events via AMA connector](https://learn.microsoft.com/en-in/azUre/sentinel/connect-services-windows-based)
- [Collecting Sysmon logs through Azure Arc (Microsoft Q&A)](https://learn.microsoft.com/en-us/answers/questions/1186333/digest-sysmon-logs-in-sentinel-with-azure-arc)
- [Azure for Students offer](https://azure.microsoft.com/en-us/offers/ms-azr-0170p/)
- [Example portfolio: Sadha-sivam/SOC-Detection-Lab](https://github.com/Sadha-sivam/SOC-Detection-Lab)
- [Example portfolio: wwd9135/Detection-Engineering](https://github.com/wwd9135/Detection-Engineering)
