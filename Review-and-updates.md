### Following upstream

The baseline is [44461eb](https://github.com/Ray-lea/Argus/commit/44461ebd2980238940e4406cdfa9691e69db6ed2). Changes require review before integration. Check changes to dependencies, helper binaries, driver downloads, IPC, permissions and installer cleanup. Re-run the Windows test matrix and document unresolved issues.


### Delivery

A main branch code push starts automated tests, native Windows builds and publication. Documentation-only pushes are ignored. A pull request cannot publish. The two supported architectures must pass their installation checks. The signing credentials are restricted to a GitHub environment tied to main. A separate job without signing keys publishes verified files. Updates require version-bound Minisign and ML-DSA-65 signatures. Windows Authenticode signing is separate and unavailable.

Use the installer from [GitHub Releases](https://github.com/theomgdev/Argus-Second-Eye/releases/latest) for in-app downloads. Complete or skip onboarding and leave update checks on. Installation requires your consent. Portable copies require manual replacement. Developer previews predating the automated channel have different trust keys. Replace them once with an automated release to join the channel.

[How releases work](https://github.com/theomgdev/Argus-Second-Eye/blob/main/RELEASING.md) · [Review record](https://github.com/theomgdev/Argus-Second-Eye/blob/main/REVIEW.md)
