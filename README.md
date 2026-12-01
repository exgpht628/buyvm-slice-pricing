# BuyVM VPS pricing: is the $3.50 Slice 1024 still real, which Slice do you need, and is BuyVPS a different company? (Full plan table and real monthly cost)

BuyVM's Slice 1024 is quoted at $3.50/month on nearly every review page, including pages updated this year. BuyVM's own price notice, sent to customers in October 2026, puts new orders for that same 1GB slice at **$5.00**, and the order store already lists 1GB at $5.00. The 2GB Slice 2048 moved from $7.00 to **$10.00** the same way. Add the $3.00 DDoS-filtered IP that most public-facing servers need and a 1GB slice runs **$8.50/month**.

Below: the full Slice lineup at the price a new order actually pays, what each add-on costs, what Stallion does not do, and the BuyVPS name collision that sends people to the wrong checkout.

> **Quick pick**
> - Small site, VPN endpoint, monitoring box: **Slice 1024, $5.00/month** (1GB RAM, 20GB SSD).
> - Control panel, database, several sites: **Slice 2048, $10.00/month** (2GB RAM, 40GB SSD).
> - Dedicated cores: **Slice 4096 and up**, $20.00 to $145.00/month.
>
> 👉 [Open the BuyVM order page and check the price in your cart](https://my.frantech.ca/aff.php?aff=7343)

## Every KVM Slice at the new-order price

The October 2026 notice says BuyVM had never raised prices before this adjustment, then absorbed increases of more than 15% from most of its facilities over six months. It lists two price columns, one for existing services at their next renewal and one for new services. Ordering today puts you in the second column.

| Plan | RAM | CPU | New-order price | Order |
| --- | --- | --- | --- | --- |
| KVM Slice 512 | 512MB | 1 vCPU, fair share | $3.00/mo | [order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1GB | 1 vCPU, fair share | $5.00/mo | [order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 2GB | 1 vCPU, fair share | $10.00/mo | [order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 4GB | 1 dedicated core | $20.00/mo | [order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8GB | 2 dedicated cores | $38.00/mo | [order the 8GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12GB | 3 dedicated cores | $56.00/mo | [order the 12GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16GB | 4 dedicated cores | $75.00/mo | [order the 16GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20GB | 5 dedicated cores | $95.00/mo | [order the 20GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24GB | 6 dedicated cores | $115.00/mo | [order the 24GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28GB | 7 dedicated cores | $130.00/mo | [order the 28GB Slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32GB | 8 dedicated cores | $145.00/mo | [order the 32GB Slice](https://my.frantech.ca/aff.php?aff=7343) |

Storage appears in the notice only for the three smallest slices: 10GB, 20GB and 40GB SSD. For the larger ones, check the order page. All Slices are sold with unmetered bandwidth and no stated cap.

The $2 / $3.50 / $7 / $15 column that review sites still publish is the pre-adjustment list, which is why their numbers read low. Existing customers move to $2.50, $4.50 and $8.50 on the three small slices at their next renewal, no earlier than July 1.

BuyVM still runs an OpenVZ product page alongside this line. OpenVZ shares one kernel across containers, so ignore it if what you want is the isolated-kernel KVM setup described everywhere else on the site.

## The $3.50 slice costs $8.50 once you add what you need

| Add-on | Price | What it covers |
| --- | --- | --- |
| DDoS-filtered IPv4 | $3.00/mo per protected IP | Layer 4–7 filtering, capacity quoted at 500+ Gbps and 700+ million packets/sec, sold in every BuyVM location |
| Automatic backups | 10% of the instance base price, $0.50/mo on 512MB and 1GB slices | Nightly run, 7 days retained, self-service restore in Stallion |
| Snapshots | 5 per location, included with every plan | Rollback points before upgrades |
| Block Storage Slab | $0.005/GB/mo, 256GB minimum | $1.28/mo at the minimum; needs a Slice in the same data center; often out of stock |

Running the totals:

- **Slice 1024** with a filtered IP and backups: $5.00 + $3.00 + $0.50 = **$8.50/month, $102.00/year**
- **Slice 2048** the same way: $10.00 + $3.00 + $1.00 = **$14.00/month, $168.00/year**
- The older arithmetic ($3.50 + $3.00 + $0.50 = $7.00) is still circulating and sits $1.50/month below what a new order pays

Whether the filtered IP is worth $3.00 depends on what the server does. For a private VPN endpoint behind no public hostname, skip it. For a game server, a public site, or anything that has annoyed someone, BuyVM's filtering is cheap next to null-routing an attack. BuyVM's marketing pages read as if protection were part of the package; the 2024 feature table lists DDoS protection as "No" with the same $3 note attached. Assume it is not included until you buy it.

👉 [Start an order and confirm the add-on lines before you pay](https://my.frantech.ca/aff.php?aff=7343)

## What the Slice price does not include

Each of these changes how you would use the server, so read them before choosing a size.

- **No hourly billing.** Services are pro-rated to the first of the month, and an order placed after the 20th is charged the remainder of the current month plus the following month. A two-hour load test costs a full month.
- **No REST API.** Automation for snapshots, IP moves, or rebuilds means writing your own scripts against the panel.
- **No firewall in the panel.** Filtering happens inside the VM with nftables, ufw or whatever you install.
- **No one-click SSH key deployment.** Keys go in after the template boots.
- **No historical graphs.** Stallion reports CPU, RAM, bandwidth and disk in real time and keeps no week-long chart.
- **No downgrade.** BuyVM's wiki says to cancel and re-order rather than shrink a Slice, so size up carefully.
- **Three data centers on two continents.** The location list is short; check yours exists before you plan around it.
- **Setup is manual.** Business-hours orders take 1–3 hours, new accounts can wait up to 24 hours for fraud checks, and weekend orders may sit until Monday.
- **Unmanaged.** Support runs on tickets through the billing portal, and the terms put backups on you no matter which add-on you buy.

The panel itself is better than that list suggests. Stallion handles start/stop/reboot, real-time resource monitoring, failover and floating IPs, IPv6 and Anycast assignment, reverse DNS, and rebuilds into 100+ templates that include TurnKey Linux appliances, OpenVPN-AS, cPanel, blogging platforms, FreeBSD, OpenBSD, NetBSD and Directadmin. Upgrades are available from inside the panel.

👉 [See the Slice sizes and templates on the order page](https://my.frantech.ca/aff.php?aff=7343)

## Backups: the one item to verify in the panel

BuyVM's plan page states that automatic backups are a paid add-on on all Dedicated KVM Slice plans at 10% of the base price, taken nightly with 7 days kept, plus 5 free snapshots per location, restored from the Backups & Snapshots tab in Stallion. A 2024 benchmarking feature table lists backups and snapshots as "No", and that table is what most comparison posts copy. A 2026 review describes the Stallion tab and the same 10% pricing, which lines up with the official page.

Treat backups as available but confirm after ordering, and keep an off-site copy of anything you cannot rebuild from a template.

## BuyVM vs BuyVPS: one letter apart, unrelated products

Searches for a BuyVM VPS pull up BuyVPS in the same results, and the two are not related. Plan names do not overlap (Slice versus S-, D- and H- series), the panels are different, and nothing is shared between them.

|  | BuyVM | BuyVPS |
| --- | --- | --- |
| Cheapest plan | KVM Slice 512, $3.00/mo, 512MB / 10GB SSD | S-2, $7.99/mo, 1 vCPU / 2GB / 30GB NVMe |
| 2GB tier | Slice 2048, $10.00/mo, 1 vCPU / 2GB / 40GB SSD | S-2, $7.99/mo, 1 vCPU / 2GB / 30GB NVMe |
| Hardware | SSD storage, unmetered bandwidth, CPU model disclosed | AMD EPYC Milan and Genoa, ECC memory, NVMe RAID10, vendor-published 122,959 IOPS 4K random read and 7,364 pgbench TPS |
| Locations | 3 data centers, 2 continents | Amsterdam and New York |
| Backups | Paid add-on, 10% of base, nightly, 7 days | Optional automatic backups up to 30 days |
| Hourly billing | No | No |
| Extras | DDoS-filtered IPs, failover and floating IPs, IPv6 and Anycast, block storage, 100+ templates | Custom ISO upload, console, self-service reinstall |

At the 2GB tier, BuyVPS is now the cheaper option: $7.99 against $10.00, with NVMe on newer EPYC silicon. BuyVM's case rests on the $3.00 entry point for 512MB, the $3.00 DDoS-filtered IPs, floating and Anycast addresses, block storage, and checkout with Alipay or Coinbase. BuyVPS publishes reproducible benchmark runs and 30-day backup retention; BuyVM publishes a filtering capacity figure and a template library.

If your plan is a single 2GB box for a Node app and you want the fastest disk per dollar, the comparison favors BuyVPS. If you need the cheapest possible KVM, IP flexibility, or attack filtering, BuyVM wins on the numbers above.

## Who should buy one, and who should not

BuyVM fits well if you want a KVM server with its own kernel for $3–$10/month, need floating, Anycast or filtered IPs without enterprise pricing, and are content to run your own firewall and backups.

It fits badly if you need hourly billing for short-lived jobs, managed backups or managed databases, an API for provisioning automation, a firewall in the control panel, dozens of regions, or instant provisioning at 3am.

## Before you check out

1. Read the cart total, not the review page. New-order prices for the small slices are $3.00, $5.00 and $10.00.
2. Decide on the $3.00 filtered IP before pointing DNS at the server.
3. Confirm backups are enabled on the Slice you picked once Stallion is open.
4. Check block storage stock if you need a Slab. The 256GB minimum runs $1.28/month and availability is unreliable.
5. Order before the 20th to avoid paying two months at once.
6. Pick the right size the first time. Downgrades are not supported.
7. Review sites list a 3-day refund window, so test the server the day it comes up.

The rule that covers most readers: 512MB for a VPN endpoint or one static site ($3.00), Slice 1024 for a small site with a database ($5.00), Slice 2048 for a panel or several sites ($10.00), and Slice 4096 or above only when a workload needs a dedicated core.

👉 [Check the current Slice 1024 price in the BuyVM cart](https://my.frantech.ca/aff.php?aff=7343)
