# Launcher security hold — 2026-12-13

**Do not distribute, install, execute, or restore the flagged launcher pending investigation.** This is not a finding that the launcher is malware or that the detection is a false positive.

Affected source branch: `launcher/intro-and-clipboard`, reported build at or near `a47841328e0962b987047519c3bfed7d63678314`. Exact binary hash and exact local build provenance are unavailable. Defender reported `Trojan:Win32/Bearfoos.A!ml`; user reports the custom launcher was quarantined. `DidThreatExecute=False` and `IsActive=True` were reported at last check. No security clearance has been established.

Source comparison against `cdc48c3fd70ead7ea752207484c9e11633870500`: the feature change enables eframe clipboard support and adds 35 registry packages to Cargo.lock (including arboard 3.7.0 and clipboard-win 5.4.3), without changing existing locked package versions, source locations or checksums. Other changes add an intro setting UI and environment propagation. This is a limited source comparison, not an audit of downloaded crate bytes or the local executable.

Release gates: independently reproduce baseline and modified Windows x64 builds with the committed lockfiles; check dependency advisories and source provenance; record SHA-256 and scan the exact binaries with updated Defender before execution. Submit the detected sample to Microsoft Security Intelligence for classification when available. No exclusions, allow-listing, restored samples, or binary changes aimed at avoiding detection. A clean scan alone does not certify a binary. Do not publish or merge the launcher contribution until the issue is resolved. Keep the performance experiment separate and on hold until the device is cleared.

Microsoft submission: https://www.microsoft.com/en-us/wdsi/filesubmission
