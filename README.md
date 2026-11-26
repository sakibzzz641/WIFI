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
chmod +x sakib_r.py
```

### 3. Run the script with root privileges

```bash
sudo python3 sakib_r.py
```






---

### 📝 What to do next:
Before uploading to GitHub, open the `README.md` file and replace `YourGitHubUsername` with your actual GitHub username (in the links). 

**Tell me when you are ready for the final file!** (It will be the `LICENSE` file, which gives your project legal protection).
