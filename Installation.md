### Install or build

[Download Argus Second Eye](https://github.com/theomgdev/Argus-Second-Eye/releases/latest) for your PC. Choose x64 for Intel and AMD, or ARM64 for Windows on Arm. Windows Authenticode signing is unavailable. Keep Windows security protections enabled.

- **Installer** — Choose the file ending in `-setup.exe` for in-app updates. Use a protected Program Files directory for privileged features.
- **Portable** — Choose the other executable for your architecture. Start as a standard user. Replace the file manually when a new version is available.
- **Source** — Follow the [Windows build instructions](https://github.com/theomgdev/Argus-Second-Eye#build-on-windows). Each release includes `SOURCE.txt` with the commit used for the build.

After 0.10.7 the default follows your Windows display language and preferred languages, with English as the fallback. A translation you explicitly saved in Settings takes priority. On 0.10.7 you can select the system language manually. If you used the early 0.9.2 preview, download a published build once to switch to the new update keys.

### Choose a permission level

- Standard privileges cover process lists, graphs and the live Windows endpoint table.
- Process traffic needs ETW. The optional service or an elevated application can supply it. The service gives eligible programs in your account access to management actions.
- Administrator startup elevates the application each time. Keep the executable and its parent folders protected.
- Kernel sensors use PawnIO on x64. They are independent of network inspection. After an unclean stop, affected probes remain blocked across upgrades.
- Task Manager replacement affects the entire PC. Keep Windows Task Manager available during evaluation.

### Remove

Restore Windows Task Manager before removing the service. Revoke administrator startup. Exit the tray application, then use Windows Installed apps. For portable copies use Clean up system components before deleting the executable. Other hardware tools may depend on PawnIO.
