# 🎯 Social Spot - Understand Phishing!

Welcome to **Social Spot**, a premium, locally hosted phishing simulation lab. This tool is designed for cybersecurity students and ethical hackers to understand the mechanics of social engineering, credential harvesting, and secure UI development.

> ⚠️ **LEGAL DISCLAIMER:** This tool is strictly for **EDUCATIONAL AND ETHICAL** purposes. Do not use this to target real individuals. All captured data is stored locally on your machine (`master_logs.txt`) and is never transmitted to any external server. The developer (HackSpot) is not responsible for any misuse.

---

### 📸 Screenshots

![image](https://user-images.githubusercontent.com/...)
![image](https://user-images.githubusercontent.com/...)
*The real-time data capturing Admin Dashboard.*

---

## ✨ Features

- **Multiple UI Templates:** High-quality, mobile-responsive templates (Instagram, Gmail, Facebook).
- **Dynamic Profile Picture (PFP):** Auto-fetch and display profile pictures from local storage or URL.
- **Admin Dashboard:** A sleek, dark-red themed dashboard (`admin.php`) to view captured credentials in real-time.
- **Cloudflare Tunnel Integration:** Automatically generates a public link for remote testing.
- **Auto-Logging:** Captures are cleanly formatted and saved into a master log file.

---

### 🚀 Quick Setup

Copy and paste the following commands one by one in your Terminal:

#### # 1. Update and Upgrade System
```bash
apt update && apt upgrade -y
```

#### # 2. Install Git
```bash
pkg install git -y
```

#### # 3. Clone the Repository
```bash
git clone https://github.com/HackSpotofficial/SocialSpot.git
```

#### # 4. Navigate into the Directory
```bash
cd SocialSpot
```

#### # 5. Make the scripts executable
```bash
chmod +x requirements.sh
chmod +x socialspot.sh
```

#### # 6. Install Requirements
```bash
./requirements.sh
```

#### # 7. Run the Main Tool
```bash
./socialspot.sh
```
