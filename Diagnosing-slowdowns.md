### Start with a time interval

Record when the problem began and ended, including the UTC offset. Compare the same period in History against the previous five minutes. Check the adapter label with `list_history_metrics`, request receive and send rates using `get_history_series`, then use `get_history_processes` to rank programs.

### Separate observations from explanations

| Observation | Useful next check |
| --- | --- |
| Upload spikes while latency rises | Compare the top sender with a quiet interval. Check router queueing. |
| All traffic stops | Test the local gateway and multiple independent external targets at the same time. |
| Public addresses respond but names fail | Measure a fresh DNS lookup. A cached answer can hide a resolver delay. |
| One app owns a new listener | Verify its path, signature and firewall policy. |
| Gateway stays reachable while outside requests fail | Compare router DSL uptime and PPP events. An ISP fault is one possibility. |

Current sockets and historic traffic totals answer different questions. The task manager cannot infer past peers from byte counters. Keep the original measurements and avoid posting full endpoint data publicly.

### Optional experiment

If the issue keeps coming back, the [[Network timeline]] experiment can record gateway response times and TCP retransmissions alongside application traffic. It runs separately in PowerShell and a browser. The desktop app works without it.
