# 🔐 Digital Evidence Tamper Detection System (Kali Linux)

## 📌 Description

The **Digital Evidence Tamper Detection System** is a lightweight cybersecurity project designed to detect unauthorized modifications and deletions of files using **SHA-256 cryptographic hashing**.

This system ensures the integrity of digital evidence by generating a unique hash (fingerprint) for each file and comparing it during subsequent scans. Any change in file content results in a completely different hash value, enabling accurate tamper detection.

The project is fully implemented in **Kali Linux**, making it suitable for cybersecurity labs, students, and forensic environments.

---

## 🚀 Features

* 🔍 Detect file modification using SHA-256 hashing
* ❌ Detect file deletion
* 🗄 Store forensic logs in SQLite database
* 🌐 Web dashboard using Flask
* 📊 Display old vs new hash values
* 🧪 Works completely offline

---

## 🛠 Tech Stack

* Python 3
* SHA-256 (hashlib)
* SQLite
* Flask
* Kali Linux

---
<img width="1920" height="1200" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/5572ae78-2465-41aa-86b6-b56734113a69" />

## 📂 Project Structure

```
tamper-detection-system/
│
├── tamper_detector.py
├── app.py
├── file_integrity.db
├── monitored_files/
│   └── sample.txt
├── requirements.txt
├── README.md
└── screenshots/
```

---

## ⚙️ Installation

### 1️⃣ Update System

```bash
sudo apt update
```

### 2️⃣ Install Required Tools

```bash
sudo apt install python3-flask sqlite3 -y
```

### 3️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/tamper-detection-system.git
cd tamper-detection-system
```

---

## ▶️ Usage (Step-by-Step)

### Step 1: Create Sample File

```bash
echo "Original content" > monitored_files/sample.txt
```

---

### Step 2: Run Initial Scan (Baseline)

```bash
python3 tamper_detector.py
```

✔ Output:

```
[NEW FILE ADDED] sample.txt
```

---

### Step 3: Simulate Attack (Modify File)

```bash
echo "Hacked data" >> monitored_files/sample.txt
```

---

### Step 4: Run Detection Scan

```bash
python3 tamper_detector.py
```

✔ Output:

```
[ALERT] File Modified: sample.txt
```

---

### Step 5: Run Web Dashboard

```bash
python3 app.py
```

Open browser:

```
http://127.0.0.1:5000
```

---

## 📊 Output

The dashboard displays:

* Filename
* Alert Type (MODIFIED / DELETED)
* Old SHA-256 Hash
* New SHA-256 Hash
* Timestamp

---

## 🔍 How It Works

1. System scans files and generates SHA-256 hashes
2. Stores baseline hashes in SQLite database
3. Re-scans files periodically or manually
4. Compares current hash with stored hash
5. Logs alerts if mismatch or deletion detected
6. Displays results in a web dashboard

---

## 📸 Screenshots

Add the following screenshots in the `screenshots/` folder:

* 📷 Terminal showing detection
* 📷 SQLite table output
* 📷 Flask dashboard

---

## 🎯 Future Improvements

* Real-time monitoring (inotify)
* Email alert system
* PDF report generation
* Database encryption
* User authentication

---

## 🧠 Key Concept

**SHA-256 Avalanche Effect:**
Even a single character change in a file produces a completely different hash value, making it highly reliable for tamper detection.

---

## 👨‍💻 Author

**Your Name**
B.Tech Student | Cybersecurity Enthusiast

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
