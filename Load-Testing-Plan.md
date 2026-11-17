*Planned. Results will be added after the experiments.*

## User types (Locust)
- **Shoppers:** browse, log in, buy → API load
- **Viewers:** fetch the playlist and the newest segment every few seconds → video load

## Variables
| Independent | Dependent |
|---|---|
| Concurrent viewers / shoppers | Latency (p50 / p95) |
| Spawn rate | Requests per second |
| Viewer : shopper ratio | Error rate |
| Edge cache on / off | Pod CPU / memory, HPA replica count |
| | Origin (stream-vm) request rate |

## Experiments
1. **API scaling:** ramp up shoppers, then watch the api HPA and latency
2. **Video scaling:** ramp up viewers, then watch video-edge scale out
3. **Cache vs. no cache:** how much load the edge keeps off the origin

Locust runs from a temporary VM (e2-standard-4), because a home connection can't download hundreds of video streams at once.
