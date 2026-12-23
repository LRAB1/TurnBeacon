# TurnBeacon

[Download the APK and desktop bridge](https://github.com/LRAB1/TurnBeacon/releases/latest) · [Privacy](PRIVACY.md) · [Watch the simulated display](media/demo.mp4)

<img src="media/working.png" width="24%" alt="One active task"> <img src="media/plan-progress.png" width="24%" alt="Two tasks with progress"> <img src="media/complete.png" width="24%" alt="Completion"> <img src="media/failed.png" width="24%" alt="Failure">

A 25×25 Glyph Toy for local Codex Desktop and CLI sessions. Version 1.0.0. Independent software, unaffiliated with OpenAI or Nothing. Requires a computer running Codex with local session logging.

## Pair on a trusted network

1. Install the signed APK and extract the desktop zip. On Ubuntu with Python 3.10+ run `hostname -I` to find the computer's LAN address.
2. In the extracted folder run `python3 bridge.py --bind 192.168.1.23`, substituting that address. Keep the terminal open. The code is shown only in an interactive terminal. Without --bind the bridge listens on localhost.
3. On the phone open TurnBeacon, enter that IPv4 address and the 24-character code, then tap **Test and save**. Allow UDP 47631 from the phone if required. Avoid port forwarding. Requests and replies are authenticated. Status is visible to network observers.
4. In Nothing settings enable TurnBeacon under Glyph Toys, then select it on the matrix. Start a Codex task. A blank display is normal when idle. Pairing alone does not activate a toy.
5. Stop with Ctrl+C. To change the code, stop the bridge and move ~/.config/glyphcodex/pairing aside before restarting.

## Optional Ubuntu login service

After testing, stop the manual bridge. If you have the temporary systemd bridge running, use `systemctl --user stop glyphcodex`. In the extracted directory run `bash install.sh 192.168.1.23` with your own private LAN address. This starts the service now and at user login. No sudo is needed. Use a reserved DHCP address or repeat the command if it changes. The service uses the default Codex home unless CODEX_HOME is set in the user service environment.

- Show the code privately with `bash install.sh --code`.
- Check health with `systemctl --user status glyphcodex`.
- Stop or resume with `systemctl --user stop glyphcodex` or `systemctl --user start glyphcodex`.
- Remove the login service with `bash install.sh --remove`. Pairing survives removal.

See [Privacy](PRIVACY.md) for network and storage details. Keep both devices on a trusted network.

## What appears

- Spinning ring and count of active top-level turns (9 means 9 or more). When every active turn has a plan, the ring shows completed steps across those plans. A full ring still waits for final status.
- A check inside a dotted ring appears for 60 seconds after all turns complete. An explicit error shows an X in the ring after the group finishes. Interruptions suppress success. Idle and missing updates leave the matrix blank.
- The bridge remembers the latest group failure for up to two minutes, even if a newer task completes. When polling resumes it sends the X for six seconds of regular polling before returning to live status. An isolated poll followed by a gap over five seconds restarts that window. This short-lived notice is shared by clients and clears on bridge restart unless recovered from recent logs.
- The toy polls while bound. No phone foreground service or cloud account is required. OS sleep, switching toys and always-on display scheduling may limit updates.

The bridge reads local rollout JSONL under CODEX_HOME/sessions (default ~/.codex/sessions). Only status, count and progress leave the computer. Run `python3 bridge.py --status` for a local diagnostic. Logs are an internal interface. Events can be delayed or missing. A turn with no events for an hour expires. Codex reporting completion does not guarantee its answer or tests were successful.

