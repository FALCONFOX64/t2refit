# Userspace software

Recorded 2026-10-16. Reference machine: MacBookPro16,1 on Fedora.

Credit: the [t2linux](https://t2linux.org/) project ([GitHub](https://github.com/t2linux)) for Linux on Intel T2 Macs, and falconfox ([FALCONFOX64](https://github.com/FALCONFOX64)) for this repository.

Approved desktop software for that machine. Install with Fedora `dnf`, or as a Flatpak from Flathub. Burp Suite Community comes from PortSwigger. OpenSnitch comes from the Fedora repositories or from GitHub.

None of these touch Touch ID, the T2 services, or the display mux. firewalld and SELinux are already on. Keep both on. The Touch ID setup depends on SELinux staying enforcing. Nothing was installed to record this list, and `/etc` was not modified.

This page records an approved install list. It is not a measurement from the 2026-10-06 scan in `docs/hardware-scan.md`. The install-status section below is a later read-only check of what is present. Whether these packages run on this MacBookPro16,1 was not measured. Label: open. The note on each row is why the package was approved.

Home for each package is Fedora packaging, Flathub, GitHub, or PortSwigger, as the row says. This repo records the list. The named upstream ships the package.

## Constraints

- Use Fedora `dnf` or Flathub. OpenSnitch may also come from GitHub. Burp Suite Community comes from PortSwigger.
- Leave Touch ID, the T2 services, and the display mux out of these installs.
- Keep firewalld and SELinux on. SELinux stays enforcing, because the Touch ID setup depends on it. Touch ID enrollment on a macOS-free disk is documented as blocked in `docs/gap-analysis.md`.
- Use the testing tools only on networks and systems the person running them is authorized to test.
- On this Mac, do not install a third-party kernel module or disable SELinux to make a security tool run. If a tool asks for that, check with the team first.

## Email clients

| Application | Install | Note |
| --- | --- | --- |
| Thunderbird | `sudo dnf install thunderbird` | Best all-round choice. OpenPGP is built in. It works with Gmail, Microsoft 365, and IMAP, and it handles calendars. |
| Evolution | `sudo dnf install evolution evolution-ews` | GNOME-native option. The `evolution-ews` add-on connects to Exchange and Microsoft 365. |
| Geary | `sudo dnf install geary` | Simple and lightweight, for basic IMAP mail. |
| Betterbird | Flathub | Thunderbird with extra fixes and features. |
| Proton Mail Bridge | Flathub | Only needed when using Proton Mail with Thunderbird or Evolution. |

## Cybersecurity tools for this Mac

| Application | Install | Note |
| --- | --- | --- |
| firewalld and SELinux | Already on. Leave both on. | The Touch ID setup depends on SELinux staying enforcing. |
| KeePassXC | `sudo dnf install keepassxc` | Password manager. The vault stays on the Mac. |
| Bitwarden | Flathub | Alternative when the vault should sync to the cloud. |
| Lynis | `sudo dnf install lynis` | Security audit via `sudo lynis audit system`. |
| AIDE | `sudo dnf install aide` | Alerts when system files change. |
| ClamAV | `sudo dnf install clamav clamav-update` | On-demand malware file scans. |
| OpenSnitch | Fedora repositories or GitHub | Asks before any application makes an outbound connection. |
| GnuPG / Kleopatra | `sudo dnf install kleopatra` | Encryption and signing keys. |
| YubiKey Manager | `sudo dnf install yubikey-manager` | Sets up hardware security keys, if used. |

## Testing and analysis tools

Only on networks and systems the person running them is authorized to test.

| Application | Install | Note |
| --- | --- | --- |
| Wireshark | `sudo dnf install wireshark` | Packet capture. |
| Nmap | `sudo dnf install nmap` | Network scanning. |
| OWASP ZAP | Flathub | Web application testing. |
| Burp Suite Community | PortSwigger | Web application testing. |

## Install status

Read-only check. Label: observed. Queries: `rpm -q`, `dnf list --installed`, `flatpak list`, `command -v`, plus `systemctl is-active firewalld` and `getenforce`. `rpm -q` exited 21 because some named packages are absent; each package still returned a status. Flatpak 1.18.4 is present and `flatpak list` returned no applications. No other query failed.

- **Thunderbird** — dnf — not installed
- **Evolution** — dnf — not installed
- **evolution-ews** — dnf — not installed
- **Geary** — dnf — not installed
- **Betterbird** — Flathub — not installed
- **Proton Mail Bridge** — Flathub — not installed
- **firewalld** — dnf — installed, active
- **SELinux** — system — Enforcing
- **KeePassXC** — dnf — not installed
- **Bitwarden** — Flathub — not installed
- **Lynis** — dnf — not installed
- **AIDE** — dnf — not installed
- **ClamAV** (`clamav`) — dnf — not installed
- **clamav-update** — dnf — not installed
- **OpenSnitch** — Fedora repos or GitHub — not installed
- **GnuPG** (`gnupg2`) — dnf — installed
- **Kleopatra** — dnf — not installed
- **YubiKey Manager** (`yubikey-manager`) — dnf — not installed
- **Wireshark** — dnf — not installed
- **Nmap** — dnf — not installed
- **OWASP ZAP** — Flathub — not installed
- **Burp Suite Community** — PortSwigger — not installed

## Caution

On this Mac, do not install a third-party kernel module or disable SELinux just to make a security tool run. If a tool asks for that, check with the team first.
