# 🎯 Social Spot - Understand Phishing!

Welcome to **Social Spot**, a premium, locally hosted phishing simulation lab. This tool is designed for cybersecurity students and ethical hackers to understand the mechanics of social engineering, credential harvesting, and secure UI development.

> ⚠️ **LEGAL DISCLAIMER:** This tool is strictly for **EDUCATIONAL AND ETHICAL** purposes. Do not use this to target real individuals. All captured data is stored locally on your machine (`master_logs.txt`) and is never transmitted to any external server. The developer (HackSpot) is not responsible for any misuse.

---

## 📸 Screenshots

![Terminal Interface](image/terminal.png)
*The Dark Red CLI interface.*

![Admin Dashboard](image/dashboard.png)
*The real-time data capturing Admin Dashboard.*

---

## ✨ Features

- **Multiple UI Templates:** High-quality, mobile-responsive templates (Instagram, Gmail, Facebook).
- **Dynamic Profile Picture (PFP):** Auto-fetch and display profile pictures from local storage or URL.
- **Admin Dashboard:** A sleek, dark-red themed dashboard (`admin.php`) to view captured credentials in real-time.
- **Cloudflare Tunnel Integration:** Automatically generates a public link for remote testing.
- **Auto-Logging:** Captures are cleanly formatted and saved into a master log file.

---

## 🚀 Quick Setup

Copy and paste the following commands one by one in your Terminal:

```bash
# 1. Update and Upgrade System
apt update && apt upgrade -y

```bash
# 2. Install Git
pkg install git -y

```bash
# 3. Clone the Repository
git clone https://github.com/HackSpotofficial/SocialSpot.git

```bash
# 4. Navigate into the Directory
cd SocialSpot

```bash
# 5. Make the scripts executable
chmod +x requirements.sh
chmod +x socialspot.sh

```bash
# 6. Install Requirements (PHP, Python, Cloudflared)
./requirements.sh

```bash
# 7. Run the Main Tool
./socialspot.sh
