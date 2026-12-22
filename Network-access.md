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

Turn off endpoint sharing to revoke address queries. Turning off AI access also clears the grant. Previously shared results may remain with your client or model provider. See [privacy](https://github.com/theomgdev/Argus-Second-Eye/blob/main/PRIVACY.md).
