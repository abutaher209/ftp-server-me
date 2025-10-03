# FTP/FTPS/SFTP Server Setup 🚀

This repository provides ready-to-use **scripts & configs** for setting up a secure FTP server like `ftpbd.net`.

## ✨ Features
- ✅ Install & configure **vsftpd** (FTP + FTPS/TLS)
- ✅ Easy setup for **SFTP-only** (via OpenSSH)
- ✅ Firewall rules for passive mode
- ✅ Ready-to-use configs (copy-paste friendly)
- ✅ Works on **Ubuntu/Debian** servers

---

## ⚙️ Installation (FTPS with vsftpd)
```bash
git clone https://github.com/yourusername/ftp-server-setup.git
cd ftp-server-setup/scripts
chmod +x install-vsftpd.sh
./install-vsftpd.sh
```

---

## 🔒 SFTP-only Setup
```bash
cd scripts
chmod +x setup-sftp.sh
./setup-sftp.sh
```

---

## 🔥 Firewall Rules
```bash
cd scripts
chmod +x firewall.sh
./firewall.sh
```

---

## 📂 Folder Permissions
All FTP/SFTP data stored inside `/home/<username>/FTP-2`.

---

## 🛠️ Tested on
- Ubuntu 22.04 LTS
- Debian 12 (Bookworm)

---

## 📜 License
MIT License
