# TurnBeacon 1.0.0 · Nothing Phone (3)

Track local Codex tasks on the Glyph Matrix. A moving ring shows activity, a number shows how many turns are running, and a progress arc shows completed plan steps when available. A check inside a dotted ring signals completion and an X signals an error.

## Downloads

- **TurnBeacon-1.0.0.apk** installs the Android toy, listed as TurnBeacon.
- **TurnBeacon-bridge-1.0.0.zip** contains the Python 3.10+ companion, setup guide, privacy notice and optional Ubuntu login service.
- **SHA256SUMS** lets you verify both files with `sha256sum -c SHA256SUMS`.

Install both parts on a trusted LAN. Run the bridge on your computer, then pair using **Test and save** on the phone and select TurnBeacon in Glyph Toys. Existing RC users can update in place. Replace the old bridge to get the missed failure fix.

## Limitations

Only Phone (3) is targeted. The bridge depends on local Codex rollout logs. The OS may pause polling while the toy is inactive. The bridge retains the most recent group failure for up to two minutes. Status is authenticated and visible on the local network.

Independent project. No affiliation with OpenAI or Nothing.
