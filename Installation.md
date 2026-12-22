### Install or build

Open [Second Eye releases](https://github.com/theomgdev/Argus-Second-Eye/releases/latest). Select the installer for your Windows architecture to use the update channel. For portable use select the executable without the setup suffix. Windows Authenticode signing is unavailable. Test in an isolated environment first and keep Windows protections enabled.


Follow the [source build instructions](https://github.com/theomgdev/Argus-Second-Eye#build-on-windows). Each [CI run](https://github.com/theomgdev/Argus-Second-Eye/actions/workflows/second-eye.yml) builds for x64 and ARM64. A successful build provides review artifacts. Match SOURCE.txt to the commit before testing.

Use a disposable Windows environment for unsigned packages. Start with the portable binary at standard privileges. English is selected on first launch. Select a different language in Settings. To test privileged operations, use the installer in a protected Program Files folder.

### Choose a permission level

- Standard privileges cover process lists, graphs and the live Windows endpoint table.
- Process traffic needs ETW. The optional service or an elevated application can supply it. The service gives eligible programs in your account access to management actions.
- Administrator startup elevates the application each time. Keep the executable and its parent folders protected.
- Kernel sensors use PawnIO on x64. They are independent of network inspection. After an unclean stop, affected probes remain blocked across upgrades.
- Task Manager replacement affects the entire PC. Keep Windows Task Manager available during evaluation.

### Remove

Restore Windows Task Manager before removing the service. Revoke administrator startup. Exit the tray application, then use Windows Installed apps. For portable copies use Clean up system components before deleting the executable. Other hardware tools may depend on PawnIO.
