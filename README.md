# Mapbook — public releases

Beta downloads for [Mapbook](https://phfactor.net) — a privacy-first Apple-platform app that puts your Contacts on a map.

The source code lives in a private repo. This one is just a public landing pad for the signed, notarized release binaries so beta testers can download without a GitHub account.

## Latest release

See [Releases](https://github.com/phubbard/mapbook-releases/releases) for the current `.dmg`. Each release is:

- **Universal** — runs on Apple Silicon and Intel Macs.
- **Signed** with a Developer ID Application certificate (Team ID `NSR65JVW9F`).
- **Notarized and stapled** by Apple — Gatekeeper accepts it offline, no "unidentified developer" prompt.
- **Pinned by Team-ID** in its Designated Requirement, so permission grants (Contacts, Calendar, Location, EventKit) survive between updates.

## Install

1. Download the `.dmg` from the latest release.
2. Open it, drag **Mapbook** to **Applications**.
3. Launch from Applications.

## Integrity

Each release ships a `SHA256SUMS` file alongside the `.dmg`. Verify after downloading:

```bash
shasum -a 256 Mapbook-vX.Y.Z.dmg
diff <(shasum -a 256 Mapbook-vX.Y.Z.dmg | awk '{print $1}') <(awk '{print $1}' SHA256SUMS)
```

## Privacy

Mapbook reads Contacts and Calendar locally on your device. No accounts, no servers. The app's privacy posture is described in **Settings → Privacy** inside the app.

## Bug reports

Email Paul: see [phfactor.net](https://phfactor.net).
