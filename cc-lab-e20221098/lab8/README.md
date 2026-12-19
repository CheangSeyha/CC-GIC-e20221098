# Cloud Lab 8 Submission — Cost Estimation

Copy this template to `cc-lab-YOUR_ID/lab8/README.md` in your own repository. Follow [the instructions](lab8-instruction.md). Put your screenshots in `lab8/images/` and your CSV export in `lab8/estimate.csv`.

- **Student name:** CHEANG SEYHA
- **Student ID:** e20221098
- **Date completed:** 19 Dec 2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=aa5582d99ed520345412cb86dac53f460e300f52
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | $51.47 | $617.64 |
| Amazon EC2 | $50.19 | $602.31 |
| Amazon RDS for MySQL | $285.07 | $3,420.84 |
| **Total** | **$386.73** | **$4,640.76** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. **Which service costs the most in your estimate? Give one reason from its configuration.**
   - **Amazon RDS for MySQL** is the highest-cost service at **$285.07/month** (**$3,420.84** for 12 months), accounting for ~73.7% of the **$386.73/month** total estimate.
   - **Reason from configuration:** It uses a **Multi-AZ** deployment with a **`db.m6g.large`** instance running at **100% utilization/month (On-Demand)** and **100 GB of General Purpose SSD (`gp2`)** storage in `US West (Oregon)`. Multi-AZ provisions and maintains a synchronous standby instance and mirrored storage in a second Availability Zone, doubling compute and storage costs compared to Single-AZ.

2. **Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?**
   - **Cost change:** Changing from **Multi-AZ** to **Single-AZ** removes the standby instance and cross-AZ synchronous storage replication, reducing the RDS monthly and 12-month cost by roughly **half (~50%)** from **$285.07/month** (**$3,420.84** 12-month).
   - **What you lose:** You lose **high availability and automatic failover**. Without a synchronous standby replica in a separate Availability Zone, an AZ outage, hardware failure, or maintenance reboot causes database downtime until the single instance recovers, and you also lose the durability protection of synchronous cross-AZ storage replication.

3. **The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?**
   - In the `t4g.small` On-Demand configuration, the **Daily** workload runs **1 baseline instance** most of the time and scales up to **2 instances** only during an **8 hr 30 min** peak window on **Monday through Friday**.
   - Because On-Demand EC2 instances are billed only for the hours/seconds they run, you pay for the second instance only during weekday peak hours (~42.5 hours/week instead of 168 hours/week), avoiding unnecessary idle compute charges during off-peak nights and weekends.

4. **Why is it useful to estimate the cost of an architecture before deploying it?**
   - **Budget planning:** Forecasts monthly and 12-month expenses upfront to avoid unexpected AWS bills.
   - **Design trade-off analysis:** Makes it easy to compare options (such as Multi-AZ vs. Single-AZ RDS, instance types, or scaling schedules) before provisioning infrastructure.
   - **Identifying major cost drivers:** Reveals which services dominate total spend (in this architecture, RDS Multi-AZ is ~73.7% of the monthly cost) so the architecture can be right-sized early.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

- **AI suggestion:** An AI assistant verified that the 12-month total in the AWS Pricing Calculator summary (`$4,640.76`) equals `$386.73 × 12`, while the individual CSV 12-month rows (`$617.64 + $602.31 + $3,420.84`) sum to `$4,640.79` because EC2's exact monthly cost in the CSV is `$50.1925` (rounded to `$50.19` in the summary).
- **How I checked it:** I compared the exported values in [estimate.csv](estimate.csv) directly against the summary totals shown in [04-summary.png](images/04-summary.png).
