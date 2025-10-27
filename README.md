# 2025-10-27-deleted-file-recovery.md
# 🧾 Case Report: Deleted File Recovery with Autopsy
**Date:** 2025-10-27  
**Author:** Shyam (shyam-cyber07)

---

## 🎯 Objective
Recover deleted files from a Windows system image using **Autopsy**, and verify the evidence.

---

## 🧰 Environment
- **OS:** Kali Linux (host) + Windows 10 VM (target)
- **Tools Used:**
  - Autopsy 4.x
  - FTK Imager
- **Image Type:** E01 (Forensic Disk Image)

---

## ⚙️ Procedure

1. Created a test file `test_photo.jpg` in Windows and deleted it permanently.
2. Used **FTK Imager** to create a disk image:  
   `disk-image.E01`
3. Opened **Autopsy** → Created a new case → Added the E01 image as data source.
4. Navigated to *File Analysis → Deleted Files* section.
5. Found `test_photo.jpg` (status: deleted).
6. Exported recovered file to evidence folder:  
   `/evidence/recovered/test_photo.jpg`
7. Verified file integrity (file opened successfully).

---

## 📊 Findings

| Property | Value |
|-----------|--------|
| File Name | test_photo.jpg |
| Original Path | C:\\Users\\shyam\\Pictures\\ |
| Deleted On | 2025-10-26 21:05 |
| Recovery Tool | Autopsy |
| Result | File successfully recovered |

---

## 🧩 Screenshots
Add these in your GitHub folder:  
`screenshots/recovery-step1.png`  
`screenshots/recovery-step2.png`

---

## ✅ Conclusion
Deleted file successfully recovered and verified.  
Next plan: Analyze Windows registry and memory dump to trace deletion timeline.

---

## 🔒 Notes
- No real data used — all lab-generated.
- Only for **educational and ethical** practice.

---
