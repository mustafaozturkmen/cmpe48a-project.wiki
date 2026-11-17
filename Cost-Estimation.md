*Estimate from 17 Nov 2026. Prices are on-demand list prices for `europe-west1` from the GCP Cloud Billing Catalog.*

## Assumptions
- Project period: **6 weeks** (1,008 h)
- **Realistic:** resources run only during work/test sessions (**~120 h**) and are destroyed with Terraform in between. stream-vm runs ~40 h, the Locust VM ~20 h.
- **Worst case:** everything stays on for 6 weeks
- Video: 480p ≈ 1 Mbit/s ≈ 0.45 GB per viewer-hour. 8 large tests (~20 GB each) + ~5 GB dev/demo ≈ **165 GB** egress
- GKE nodes use 30 GB boot disks (default is 100 GB)

## Unit prices
| Resource | Price |
|---|---|
| e2-medium (GKE node) | $0.0369 / h |
| e2-small (VMs) | $0.0184 / h |
| e2-standard-4 (Locust VM) | $0.1474 / h |
| pd-balanced disk | $0.10 / GB-month |
| GKE cluster fee | $0.10 / h, covered by the free tier for 1 zonal cluster |
| LB forwarding rule | $0.025 / h |
| LB data processing | $0.008 / GB |
| Cloud NAT | $0.0014 / VM-h + $0.045 / GB |
| Internet egress (Europe) | $0.12 / GB |
| Cloud Functions | first 2M invocations free |
| Cloud Scheduler | first 3 jobs free |
| Cloud Storage Standard | $0.02 / GB-month |
| Artifact Registry | 0.5 GB free, then $0.10 / GB-month |

## Breakdown
| Component | Realistic | Worst case |
|---|---:|---:|
| GKE management fee | $0.00 | $0.00 |
| GKE nodes: 2 × e2-medium (+2 during tests) | $10.32 | $75.78 |
| GKE node disks: 2 × 30 GB | $0.99 | $8.28 |
| db-vm (e2-small) | $2.21 | $18.58 |
| stream-vm (e2-small, match/test only) | $0.74 | $0.74 |
| VM disks: 2 × 10 GB (kept 6 weeks) | $2.76 | $2.76 |
| Locust VM (e2-standard-4, tests only) | $2.95 | $2.95 |
| LB forwarding rule | $3.00 | $25.20 |
| LB data processing | $1.32 | $1.32 |
| Cloud NAT | $0.65 | $5.73 |
| Internet egress (~165 GB) | $19.80 | $19.80 |
| Inter-zone traffic (single zone) | $0.00 | $0.00 |
| Cloud Functions + Scheduler | $0.00 | $0.00 |
| Cloud Storage + Artifact Registry | $0.27 | $0.27 |
| **Total** | **≈ $45** | **≈ $161** |

## Budget
- The remaining free-trial credit (checked 17 Nov 2026) covers both plans: the realistic plan uses about **a quarter** of it, and even the worst case fits.
- **Main cost driver: video egress.** Controls: short test runs, few large runs, a lower-bitrate clip for the largest runs.
- **Second driver: GKE + LB left on.** Control: `terraform destroy` between sessions.
- Safeguard: $60 budget with alerts at 50 / 90 / 100%
