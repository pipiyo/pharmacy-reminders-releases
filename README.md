# pharmacy-reminders-releases

Signed release builds of **Farmacia Recordatorios** (`FarmaciaRecordatorios.exe`)
and the `latest.json` manifest the app reads to update itself.

- Only binaries and release metadata live here; the source code is private.
- Every `.exe` is signed with an Ed25519 key that never leaves the
  developer's machine. Installed apps refuse any file whose signature does not
  match the public keys built into them.
- No patient or pharmacy data is ever published here.
