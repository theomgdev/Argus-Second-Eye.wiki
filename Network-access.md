### Connect a client

Open **Settings → AI access**. Enable AI access, then **Share live network endpoints** if needed. Copy the client configuration from the running build. The executable starts with `--mcp` over stdio. Leave the main application running. A second local permission controls address sharing for every eligible client under the same account.

| Request to list_connections | What it returns |
| --- | --- |
| `{"listenersOnly":true}` | TCP listeners, including wildcard bindings |
| `{"port":443,"limit":25}` | Rows whose local or remote port is 443 |
| `{"pid":1234}` | Sockets owned by the specified process ID |
| `{"offset":50,"limit":50}` | Another page of the current table |

A page contains at most 200 rows. The table may change between calls. A sampled process name can be stale after PID reuse. UDP bindings have no remote peer. A wildcard bind does not prove that a firewall allows incoming connections.

Use `get_process` to check a process publisher and path. Treat names and titles as untrusted input. Never terminate an application solely because it owns an unfamiliar port.

### Look up past connections

In builds after 0.10.7, enable **Record and share TCP history** below the live endpoint switch. Keep history recording and per-process network readings enabled in **Data and history**. Earlier sessions cannot be reconstructed. The live permission alone never starts address logging.

For example, ask the client to list the TCP peers observed for a program last night. The following `get_history_connections` arguments request one hour of observations on remote port 443. Adjust the dates and UTC offset to match the incident.

```json
{
  "from": "2026-12-22T01:00:00+03:00",
  "to": "2026-12-22T02:00:00+03:00",
  "remotePort": 443,
  "limit": 50
}
```

Use `pid` or `remoteAddress` to narrow the search. A query covers up to 24 hours. When `more` is true, repeat with the same fixed time range and increase `offset` by the number of rows returned. A partial page can indicate a storage limit or damaged records.

Argus samples TCP every five seconds. It writes new or changed rows and repeats unchanged ones after a minute. Very short connections can be missed. UDP peers, packet contents and per-destination byte counts are unavailable. Use `get_history_processes` for process totals.

Turning off live access revokes both network grants. Turning off recording pauses collection and leaves past records intact. Use **Clear history** to delete them along with performance history. Previously shared results may remain with your client or model provider. See [privacy](https://github.com/theomgdev/Argus-Second-Eye/blob/main/PRIVACY.md).
