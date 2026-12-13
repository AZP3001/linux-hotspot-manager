# Linux Hotspot Manager

**Turn your Linux PC into a Wi-Fi hotspot you can fully control from one simple menu.**

See who's connected, kick or ban devices, limit their speed, and let it pick the best Wi-Fi channel for you.

---

## Install (2 minutes)

**1. Make a hotspot** (only once; pick your own name and password):
```bash
nmcli dev wifi hotspot ifname wlan0 con-name Hotspot ssid "MyHotspot" password "change-me-123"
```

**2. Install the tool:**
```bash
git clone https://github.com/AZP3001/linux-hotspot-manager
install -Dm755 linux-hotspot-manager/hotspot ~/.local/bin/hotspot
```

**3. Start it:**
```bash
hotspot
```
That's it. Use the **arrow keys** and **Enter**. **Esc** quits.

---

## What you can do

| You want to... | Type |
|---|---|
| Open the menu (everything is in there) | `hotspot` |
| See connected devices live | `hotspot 2` |
| Show a QR code so phones can join | `hotspot qr` |
| Kick a device | `hotspot kick phone` |
| Ban a device | `hotspot ban phone` |
| Limit everyone to 50 Mbit/s download | `hotspot limit down 50` |
| Limit one device | `hotspot limit down 10 laptop` |
| Remove all limits | `hotspot limit off` |
| Fastest Wi-Fi | `hotspot optimize speed` |
| Best range (reach further) | `hotspot optimize range` |
| Change the password | `hotspot password` |
| Give a device a nice name | `hotspot rename 2 TV` |
| Turn it off / on | `hotspot off` / `hotspot on` |
| See every command | `hotspot --help` |

Devices can be named by their number in the list, their name (the start is enough), IP or MAC.

---

## Good to know
- **It stays on.** It starts with your PC and comes back by itself after errors. Only `hotspot off` turns it off.
- **Nothing breaks.** If a new Wi-Fi setting doesn't work, your old one is put back automatically.
- **Everything is saved** (bans, limits, names) and survives restarts.
- Settings are in a plain text file: `~/.hotspot/config` (`hotspot edit` opens it).
- It asks for your password itself when a change needs admin rights.
- Your Wi-Fi interface isn't `wlan0`, or the hotspot has another name? Change line 5 of the `hotspot` file.

## Needs
Linux with NetworkManager, a Wi-Fi card that can be a hotspot, `iw` and `tc` (preinstalled on most distros).

## Self-test
`./test` checks the channel picker with fake data. Changes nothing.

## License
MIT: free to use, change and share; keep the license file.
