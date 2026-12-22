### Optional experiment for recurring slowdowns

This experiment runs outside Argus Second Eye. It uses a PowerShell script to collect measurements and a local HTML file to display them. The Windows installer does not install either file.

**Try the viewer first.** Save [second-eye.html](https://github.com/theomgdev/Argus-Second-Eye/releases/latest/download/second-eye.html), open it in a browser and select **Try demo**. The sample data is generated locally.

![Example of a simulated slowdown in the optional viewer](https://raw.githubusercontent.com/theomgdev/Argus-Second-Eye/main/docs-en/second-eye-demo.png)

### Record a slowdown

Save [second-eye-timeline.ps1](https://github.com/theomgdev/Argus-Second-Eye/releases/latest/download/second-eye-timeline.ps1) in a writable folder. Open PowerShell 7.2 or newer in that folder and run the following command to sample your gateway and system TCPv4 counters.

```powershell
./second-eye-timeline.ps1 -Samples 60 -IntervalSeconds 5
```

To include program traffic, add `-ArgusExe` followed by the full path to your trusted Second Eye executable in quotes. Keep the application open and enable **Settings → AI access** as described in [[Network access]]. Live endpoint sharing can stay off. Per-process rates require ETW. Missing measurements appear as gaps.

- Add `-Internet` to send ICMP probes to 1.1.1.1 and time system resolver queries for example.com.
- Set `-Gateway` to your router's IPv4 address if the default route is a VPN or another device. The script does not sign in to the router.
- Choose a new file with `-OutputPath`. Recordings can contain process names. Avoid posting them in public issues.

### Inspect the recording

Drop the JSONL file onto the viewer. Click a spike or use the slider to compare the five tracks at the same time.

A missed ping can indicate filtering. Resolver times include cached results. Windows reports TCPv4 retries across the whole host. The five busiest programs are a sample near the selected time and the chart sums those rates. A simultaneous spike alone cannot attribute lost packets to an application. Compare a quiet interval before changing any settings.
