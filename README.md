# WIFI 🚀

A powerful, user-friendly, and automated Python script for Wi-Fi Deauthentication attacks, Handshake Capturing, and Password Cracking using the `aircrack-ng` suite on Kali Linux.

**Developed by:** [MD. SAKIB AL HASAN](https://github.com/YourGitHubUsername)

---

## ⚠️ Disclaimer
**This tool is created for educational purposes and authorized penetration testing only.** Unauthorized access to networks or attacking networks without explicit permission is strictly illegal. The developer (MD. SAKIB AL HASAN) is not responsible for any misuse or damage caused by this program. Use it responsibly.

---

## ✨ Features

- **User-Friendly Menu:** No need to memorize complex terminal commands.
- **Auto Setup:** Automatically configures your wireless adapter into Monitor Mode.
- **Target Selection:** Choose to deauth a specific device (Station MAC) or the entire network (Router BSSID).
- **Auto-Terminal Spawn:** Automatically opens a new terminal window to capture the WPA Handshake while sending deauth packets.
- **Built-in Password Cracker:** Integrates `aircrack-ng` to perform dictionary attacks (bruteforce) on captured `.cap` files.
- **Config Memory:** Saves your custom wordlist path so you don't have to type it every time.
- **Auto Cleanup:** Restores your NetworkManager and internet connection when you are done.

---

## 🛠️ Prerequisites

Before running this script, ensure you have the following:
- **OS:** Kali Linux (or any Debian-based distro).
- **Python:** Python 3.x installed.
- **Tools:** `aircrack-ng` suite (includes `airmon-ng`, `airodump-ng`, `aireplay-ng`).
- **Hardware:** A Wi-Fi adapter that supports **Monitor Mode** and **Packet Injection** (e.g., Alfa Network adapters).

*To install `aircrack-ng` if you don't have it:*
```bash
sudo apt update
```
```bash
sudo apt install aircrack-ng
```

## 🚀 Installation & Usage

### 1. Clone the repository

```bash
git clone https://github.com/YourGitHubUsername/WIFI.git
```
```bash
cd WIFI
```

### 2. Make the script executable

```bash
chmod +x wifi.py
```

### 3. Run the script with root privileges

```bash
sudo python3 wifi.py
```

## 🕹️ How to Use the Menu
### [1] Setup Monitor Mode
- Enter your interface name (e.g., wlan0 or wlan1).

- The script kills interfering processes and starts monitor mode.

- Enter the new monitor interface name (e.g., wlan0mon or wlan1mon).

### [2] Scan Networks
- Enter the monitor interface name.

- The screen will display nearby Wi-Fi networks (BSSID), Channels (CH), and connected clients (STATION MAC).

- Press Ctrl + C to stop scanning once you note your target BSSID and Station MAC.

### [3] Deauth Attack + Auto Handshake Capture
- Enter the Target BSSID and Channel.
- Choose to attack a [1] Specific Device or [2] Entire Network.

- Enter the number of packets (e.g., 100) or 0 for an infinite loop.

- Magic: The script will automatically open a second terminal to run airodump-ng and capture the WPA Handshake (saved as .cap file) while the attack is running.

### [4] Crack Password (Bruteforce)

- Enter the name of the `.cap` file (e.g., `capture-01.cap`)
- Select a wordlist:
  - **[1] Default:** Uses Kali's default `rockyou.txt`
  - **[2] Custom:** Enter your own wordlist path. The script saves this path for next time!
  - **[3] Saved:** Use the wordlist you previously saved
- Sit back and let `aircrack-ng` find the password

### [5] Cleanup & Restore Internet
- Enter your monitor interface name.

- The script stops monitor mode and restarts NetworkManager so you can browse the internet normally again.

---

## 📜 License
This project is licensed under the MIT License.
