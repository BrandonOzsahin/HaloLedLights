# HaloLedLights

A web replacement for the outdated Magic-LED app, for SP105E Bluetooth LED controllers (Dodge Challenger halo lights).

Open the GitHub Pages site in the **Bluefy – Web BLE Browser** app on iPhone (Safari can't use Bluetooth), or in Chrome on Android or a computer. Close Magic-LED first, then tap Connect.

Features: power, colors, 7-step brightness and speed, all 201 built-in effects with search, custom names and favorites, saved presets, auto-reconnect, strip setup (chip type, color order, LED count) and a raw-command log.

Protocol: BLE service FFE0, characteristic FFE1, 5-byte commands `38 b1 b2 b3 opcode`, based on the reverse-engineered protocol in kernzerfall/sp105e-rs.
