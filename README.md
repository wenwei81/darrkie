# Rachel IT Solutions

This repository hosts a backup and disaster recovery service website for small businesses in Singapore and an interactive prototype for reviewing backup arrangements.

| Page | What you can do | Source |
| --- | --- | --- |
| [Rachel IT Solutions](https://wenwei81.github.io/darrkie/) | Explore backup and recovery services and request a quote through WhatsApp. | [Homepage](./index.html) |
| [Recovery Monitor](https://wenwei81.github.io/darrkie/backup-assurance/) | Select a workload, inspect its backup copies and retention dates, and compare restore performance with its recovery targets. | [Prototype](./backup-assurance/index.html) |

## Try a backup review

Open Recovery Monitor and select **Retail point of sale**. Follow its backup copy from the primary site in Tampines to the vault in Kuala Lumpur. Then check the workload’s compliance evidence for overseas transfers. This example shows how a copy’s location affects what a reviewer needs to verify.

The prototype uses synthetic workloads and saves edits in the current browser. All timestamps are in UTC.

## Preview locally on Windows

With Git and Python installed, run these commands in PowerShell. If you already have a local copy, run the last command from the repository folder.

```powershell
git clone https://github.com/wenwei81/darrkie.git
cd darrkie
py -m http.server 8000 --bind 127.0.0.1
```

Open the [local homepage](http://127.0.0.1:8000/) or the [local Recovery Monitor](http://127.0.0.1:8000/backup-assurance/). Press **Ctrl+C** in PowerShell to stop the server.
