**Pay-per-view "fake live" sports broadcast** on Google Cloud. This is the CMPE 48A Cloud Computing term project, done individually.

Users buy access to a match and watch it "live" at kickoff. A pre-recorded match is replayed in real time as an HLS live stream, so every viewer sees the same moment and there are no replays.

## Pages
- [[Architecture]]: components, how they interact, networking
- [[Load Testing Plan]]: Locust experiments
- [[Cost Estimation]]: unit prices, breakdown, budget
- [[Phase 1 Report]]: submitted report (PDF)

## Stack at a glance
| Requirement | Used for |
|---|---|
| Kubernetes (GKE) | `frontend`, `api`, `video-edge` (Deployments + HPA) |
| Compute Engine VMs | `stream-vm` (video origin), `db-vm` (PostgreSQL) |
| Cloud Functions | start/stop broadcast, handle new match uploads |

Region: `europe-west1` (single zone `europe-west1-b`).
