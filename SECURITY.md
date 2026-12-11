# Security policy

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Report it privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. Include the app version (Settings), the device and Android version,
the steps to reproduce and what an attacker could gain. Do not include account cookies, tokens
or other session data; mask them in logs and diagnostic reports.

You will get an answer as soon as possible. Once a fix is released, the report can be made public
with credit to you, if you wish.

## Scope

- The Android app (`base/app`), its hosts, engine, extensions runtime and APIs (`base/`).
- The release and update pipeline (`.github/workflows/`, APK signing, in-app update check).
- Tools in `tools/` that handle device logs or session data.

Weaknesses in Spotify, YouTube Music or other third-party services are out of scope: report them
to those services.

## Supported versions

Only the latest release (and the latest beta) receive security fixes.
