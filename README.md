# 🎯 Social Spot - The purpose of making this tool is not something illegal, its purpose is to understand what phishing is and how it happens.

Welcome to **Social Spot**, a premium, locally hosted phishing simulation lab. This tool is designed for cybersecurity students and ethical hackers to understand the mechanics of social engineering, credential harvesting, and secure UI development.

> ⚠️ **LEGAL DISCLAIMER:** 
> This tool is strictly for **EDUCATIONAL AND ETHICAL** purposes. Do not use this to target real individuals. All captured data is stored locally on your machine (`master_logs.txt`) and is never transmitted to any external server. The developer (HackSpot) is not responsible for any misuse.

---

## ✨ Features
- **Multiple UI Templates:** High-quality, mobile-responsive templates (Instagram, Gmail, Facebook).
- **Dynamic Profile Picture (PFP):** Auto-fetch and display profile pictures from local storage or URL.
- **Admin Dashboard:** A sleek, dark-red themed dashboard (`admin.php`) to view captured credentials in real-time.
- **Cloudflare Tunnel Integration:** Automatically generates a public link for remote testing.
- **Auto-Logging:** Captures are cleanly formatted and saved into a master log file.

---

## 🚀 Quick Setup

1. **Install Requirements:**
   Run the requirement script to install PHP and Cloudflared automatically:
   ```bash
   chmod +x requirements.sh
   ./requirements.sh
