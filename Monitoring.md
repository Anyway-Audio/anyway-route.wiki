# Monitoring

The page shows health and alerts. For a wall display, graphs or messages at night, use the metrics.

## Turn metrics on

```
anyway-route run --metrics 9100
```

As a service, add `--metrics 9100` to its options: [Run the engine](Run-the-engine#give-the-service-options). Then:

```
curl http://192.0.2.10:9100/metrics
```

The text is Prometheus's. It is off by default, read-only, and answers only this computer and its own subnet.

## Prometheus

```yaml
scrape_configs:
  - job_name: anyway-route
    static_configs:
      - targets: ["192.0.2.10:9100", "192.0.2.11:9100"]
```

Use addresses or `.local` names. Other names are refused.

Ready-made alert rules: [docs/prometheus-alerts.yml](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/prometheus-alerts.yml). Their limits are starting points.

## What to watch

| Question | Metric |
|---|---|
| Is anything failing? | `anyway_route_healthy` is 0 |
| Is a route silent? | `anyway_route_subscription_silent` is 1 |
| Is audio lost? | `anyway_route_subscription_packets_lost_total` rises |
| Did listeners hear a gap? | `anyway_route_subscription_dropouts_total` rises |
| Did the sender's sound card stop? | `anyway_route_input_device_stops_total` rises |
| Did packets arrive and not play? | `anyway_route_subscription_unplayed_longest_seconds` is high |
| How close is it to a gap? | `anyway_route_subscription_headroom_seconds` nears 0 |
| Is the clock locked? | `anyway_route_clock_locked` is 1 |
| Does the leader keep changing? | `anyway_route_clock_leader_changes_total` rises |
| Is a second clock sending? | `anyway_route_ptp_master_sync_rate_ratio` is over 1.5 |
| Did it restart? | `anyway_route_start_time_seconds` changed |

Routes appear by number, not name, because names can be private. `--metrics-names` adds the names and the leader's identity.

Every metric: [docs/metrics.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/metrics.md).

## Without Prometheus

- **The history** is on the page, and in `patch.log` beside the patch file.
- **The service log:** `journalctl --user -u anyway-route -e` on Linux.
- **Over AES70:** any controller can read the alerts and counts. See [Control it over AES70](Control-it-over-AES70).

The clock appliance has metrics of its own: [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki/Monitoring).
