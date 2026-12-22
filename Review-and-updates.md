### Following upstream

The baseline is [44461eb](https://github.com/Ray-lea/Argus/commit/44461ebd2980238940e4406cdfa9691e69db6ed2). Changes require review before integration. Check changes to dependencies, helper binaries, driver downloads, IPC, permissions and installer cleanup. Re-run the Windows test matrix and document unresolved issues.

### Delivery

Automatic builds have read-only repository permissions. They do not receive release keys. Second Eye checks its own GitHub release feed. The updater requires version-bound Minisign and ML-DSA-65 signatures. Windows publisher signing is separate. A preview build may have no signed feed yet.

See the [review record](https://github.com/theomgdev/Argus-Second-Eye/blob/main/REVIEW.md) for coverage and remaining risks.
