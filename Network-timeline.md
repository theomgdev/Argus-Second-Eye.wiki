### Record the next slowdown

PowerShell 7.2 or newer is required. Use a local folder for recordings. In a source checkout run

```powershell
./scripts/second-eye-timeline.ps1 -Samples 60 -IntervalSeconds 5 -Internet -ArgusExe ./target/release/argus.exe
```

For a packaged preview, open PowerShell in its extracted folder and substitute `./second-eye-timeline.ps1` and `./argus.exe`. Keep the main app open. AI access is required for application names and rates. Live IP sharing is optional. Traffic counters depend on ETW. If the host has no counters, the recording shows a gap instead of reporting zero use.

- Leave out `-ArgusExe` and its path to measure connectivity without the task manager.
- Leave out `-Internet` for gateway and system TCPv4 measurements only. The optional internet checks send ICMP to 1.1.1.1 and ask the system resolver for example.com.
- Set `-Gateway` to your router's IPv4 address if the default route is a VPN or another device. The probe makes no attempt to log in or read router settings.
- Choose a new file with `-OutputPath`. Recordings can contain process names. Avoid uploading them to public issues.

### Inspect

Open [second-eye.html](https://github.com/theomgdev/Argus-Second-Eye/blob/main/docs-en/second-eye.html) from your local copy in a browser. Drop the JSONL recording into the page. Click a spike or use the time slider. All five tracks move together. **Try demo** generates synthetic data locally.

A missed ping can indicate filtering. Resolver times include cached results. Windows reports TCPv4 retries across the whole host. The five busiest programs are a sample near the selected time and the chart sums those rates. A simultaneous spike alone cannot attribute lost packets to an application. Compare a quiet interval before changing any settings.
