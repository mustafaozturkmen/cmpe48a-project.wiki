*Tentative design (Phase 1, 18 Nov 2026).*

![Architecture](files/architecture.png)

Blue: page and API traffic · Orange: video traffic · Green: serverless broadcast lifecycle · Purple: load testing. ([SVG version](files/architecture.svg))

## Components
| Component | Type | Role |
|---|---|---|
| External Application Load Balancer | GKE Ingress | The only public entry point. `/` → frontend, `/api/*` → api, `/live/*` → video-edge |
| **frontend** | K8s Deployment + HPA | Web page with the HLS player (nginx + hls.js) |
| **api** | K8s Deployment + HPA | Login (JWT), match catalog, purchases. Issues a **signed, expiring watch-token** |
| **video-edge** | K8s Deployment + HPA | nginx: checks the token locally (`secure_link`), **caches** video segments, and fetches from the origin only on a cache miss |
| **stream-vm** (e2-small) | Compute Engine VM | **Origin**: `ffmpeg -re` turns the match file into a live HLS stream. Runs only during a match |
| **db-vm** (e2-small) | Compute Engine VM | PostgreSQL: users, matches, purchases |
| **start-broadcast / stop-broadcast** | Cloud Functions + Cloud Scheduler | Start/stop stream-vm at kickoff and at the final whistle |
| **on-match-upload** | Cloud Function (Storage trigger) | Marks a newly uploaded match as ready (`POST /api/match-ready` + secret header) |
| Cloud Storage | Bucket | Pre-encoded 480p match videos |

## How the parts interact
1. **Browse and buy:** browser → LB → frontend / api → db-vm
2. **Start watching:** the api checks the purchase *once* and returns a watch-token
3. **Watch:** every ~4 s the player fetches the playlist and the newest segment from `/live/*`. The edge serves it from its cache, so only the first request for each segment reaches the origin. Origin load stays flat while the edge tier scales out.
4. **Lifecycle:** Scheduler → start-broadcast → stream-vm boots, reads the match from the bucket, and starts ffmpeg. stop-broadcast stops it at the end.

## Networking and security
- One custom VPC, one subnet, one zone (no inter-zone traffic cost)
- Only the load balancer is public. **VMs have private IPs only.**
- **Cloud NAT** gives the VMs outbound-only internet access (package installs)
- **Private Google Access** lets stream-vm read Cloud Storage without a public IP
- Firewall: deny all inbound by default, then allow:
  - Google LB health-check ranges → GKE nodes
  - GKE pod range → db-vm `:5432`, stream-vm `:80`
  - IAP range → `:22` (SSH)
- No Serverless VPC connector (~$10–15/month): the functions use the Compute Engine API or the public api with a shared secret
