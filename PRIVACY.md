# TurnBeacon privacy notice

Version 1.0.0 · Independent software by LRAB1

The desktop bridge reads local Codex session files to calculate task status. Those files may contain prompts, code, paths and responses. The bridge parses them on your computer and keeps tracking data in memory. It does not create a second copy of your logs or send their contents to your phone.

The phone polls the computer over UDP on port 47631 while the toy is active or when you test pairing. The devices exchange authentication data and a short status containing activity, task count, progress or outcome. Local network observers can see IP addresses and read the status. Authentication does not encrypt these messages. Use a trusted network and never forward this port to the internet.

The computer stores a shared code in ~/.config/glyphcodex/pairing. The phone saves it and the computer address in app-private preferences. Anyone with the code and network access can query task status. Keep it private. The optional login service stores the chosen IP address in its systemd unit. System logs may include that address.

TurnBeacon has no analytics, advertising, developer-operated cloud service or account registration. Nothing OS controls matrix display and scheduling. Codex and download providers have their own policies.

To stop sharing, stop the desktop bridge. To remove saved data, remove the login service, delete the pairing file and clear the Android app's storage or uninstall it. This leaves your own Codex history intact. For questions use the distribution repository's issue tracker. Never include a pairing code or session logs in a public issue.
