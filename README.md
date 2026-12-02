# Keith Galway – Cybersecurity & Cyberforensics Portfolio

Cybersecurity student at **Lenoir-Rhyne University** with hands-on experience in digital forensics, evidence handling, and cloud security monitoring.
This repository collects my cyberforensics labs and a final project from Network & System Security, with write-ups that document my process, findings, and lessons learned.

---

## 📂 Quick Links

- [Forensics Labs](./forensics-labs/)
- [Final Project: Azure Honeypot & Microsoft Sentinel](./final-project/)
- [About Me](#-about-me)
- [Contact](#-contact)

---

## 👋 Welcome

Welcome to my portfolio. I'm a junior at Lenoir-Rhyne University studying cybersecurity. This repository reflects my work from **Cyber Forensics (CSC 317)** and **Network & System Security (CSC 227)**, covering forensic imaging, file recovery, artifact analysis, and cloud-based security monitoring. Each project is documented step by step, with screenshots and a short reflection on what I learned.

---

## 🔹 Summary

| Project | Focus | Tools |
|---|---|---|
| [Forensic Imaging](./forensics-labs/01-forensic-imaging/) | Creating a forensic image and adding it to an evidence tree | FTK Imager |
| [Lab 3: File Carving](./forensics-labs/02-file-carving/) | Recovering a permanently deleted JPG from unallocated space | FTK Imager, Autopsy |
| [Lab 4: Overwriting & Fragmentation](./forensics-labs/03-overwrite-fragmentation/) | How data damage, overwriting, and fragmentation affect recovery | HxD, Autopsy |
| [Forensic Artifact Analysis](./forensics-labs/04-forensic-artifacts/) | Reconstructing a timeline from Windows artifacts in a disk image | Autopsy |
| [Final Project: Azure Honeypot](./final-project/) | Cloud VM honeypot with log collection and SIEM monitoring | Azure, Microsoft Sentinel |

---

## 📚 Relevant Coursework

| Course | Title |
|---|---|
| CSC 175 | Information Technology |
| CSC 210 | Ethical Issues in Information Technology |
| CSC 217 | Cyber Crime & Governance |
| CSC 227 | Network & System Security |
| CSC 317 | Cyber Forensics |
| CSC 350 | Database Management |

---

## 🗂️ Repository Structure

```
Cybersecurity-Portfolio/
├── README.md
├── LICENSE
├── forensics-labs/
│   ├── 01-forensic-imaging/
│   │   └── Forensic_Imaging_Report.pdf
│   ├── 02-file-carving/
│   │   └── Lab3_File_Carving_Report.pdf
│   ├── 03-overwrite-fragmentation/
│   │   └── Lab4_Overwriting_and_Fragmentation_Report.pdf
│   └── 04-forensic-artifacts/
│       └── Forensic_Artifact_Analysis_Report.pdf
└── final-project/
    └── KGCSFinal.pdf
```

---

## 🛠️ Skills & Tools

**Skills:** Forensic imaging · Hash verification · File carving · Data recovery · Hex editing · Windows artifact analysis · Timeline reconstruction · Cloud resource configuration · Log collection and querying · Technical documentation

**Tools:** FTK Imager · Autopsy · HxD · Microsoft Azure · Microsoft Sentinel · Log Analytics (KQL) · Windows Defender Firewall

---

## 🔬 Cyberforensics Labs

### Forensic Imaging
- **Objective:** Create a forensic image and add it to the evidence tree.
- **What I did:** Created the source files, added them to the evidence tree, generated an evidence image, and saved it to a case folder.
- **Tools:** FTK Imager
- 📄 [View write-up](./forensics-labs/01-forensic-imaging/Forensic_Imaging_Report.pdf)

### Lab 3: File Carving
- **Objective:** Recover a permanently deleted image using file carving.
- **What I did:** Created a folder, added an image, and deleted it. I then created a forensic image, verified its hash, loaded it into Autopsy, and configured file carving for JPG files. The deleted image and its hex data were recovered.
- **Key takeaway:** Deleted data often remains in unallocated space, the disk space the file system marks as free, and file signatures (unique byte patterns at the start of a file) make it possible to find and rebuild it.
- **Tools:** FTK Imager, Autopsy
- 📄 [View write-up](./forensics-labs/02-file-carving/Lab3_File_Carving_Report.pdf)

### Lab 4: Overwriting & Fragmentation
- **Objective:** See how data corruption, overwriting, and fragmentation affect recovery.
- **What I did:**
  - *Lab A:* Edited the middle data of one JPG and zeroed the header of another in HxD, then examined all three versions in Autopsy.
  - *Lab B:* Removed a fragment from a JPG, saved the original bytes, and restored them with paste-write to repair the image.
- **Key takeaway:** Fragmentation is an organization problem, so the data is still there but scattered. Overwriting destroys the data itself, and once new data replaces old data it cannot be reversed.
- **Tools:** HxD, Autopsy
- 📄 [View write-up](./forensics-labs/03-overwrite-fragmentation/Lab4_Overwriting_and_Fragmentation_Report.pdf)

### Forensic Artifact Analysis
- **Objective:** Investigate a disk image for evidence of possible data exfiltration.
- **What I did:** Identified user accounts, then examined USB device history, Recent Documents (LNK files), Run Programs (prefetch), web history and downloads, spreadsheet metadata, deleted files, and the Recycle Bin.
- **Findings:** A USB device connected at 21:26. Excel ran at 21:27, the related LNK file was accessed at 21:27, and the spreadsheet metadata shows activity at 21:28. Web history and the Recycle Bin held nothing relevant.
- **Key takeaway:** These artifacts form a consistent timeline, but they do not prove the file was copied to the USB device. A single artifact can't establish intent, timestamps can be altered, and automated processes create artifacts too, so conclusions need corroboration.
- **Tools:** Autopsy
- 📄 [View write-up](./forensics-labs/04-forensic-artifacts/Forensic_Artifact_Analysis_Report.pdf)

---

## 🎓 Final Project: Azure Honeypot with Microsoft Sentinel

**Course:** Network & System Security (CSC 227)

I built a honeypot in Microsoft Azure to attract and log attacker activity, and connected it to a SIEM for monitoring.

**What I built:**
1. Created a resource group and virtual network in East US.
2. Deployed a Windows 11 virtual machine named `CORP-NET` (named to look like a real corporate system rather than a honeypot).
3. Intentionally weakened the VM by disabling Windows Defender Firewall and adding a network security group rule that allows all inbound traffic.
4. Created a Log Analytics workspace and connected it to Microsoft Sentinel using the Windows Security Events connector and the Microsoft Monitoring Agent.
5. Verified log collection by querying the `SecurityEvent` table with KQL.

**Results:** The VM ran for a little over 4 hours without receiving attack traffic, and I shut it down when my free account credits ended. Log collection from the VM into Sentinel was confirmed working.

**Planned next steps:** Query the logs for failed login attempts, extract attacker IP addresses into a spreadsheet, upload it as a Sentinel Watchlist, and build a workbook with a map showing where attacks originated.

**What I learned:** How to deploy and configure resources in Azure, how security events flow from a VM to a log repository, and how failed logins and source IPs can be tracked and visualized.

📄 [View full presentation](./final-project/KGCSFinal.pdf)

---

## 🙋 About Me

I'm a junior at Lenoir-Rhyne University majoring in cybersecurity. I enjoy hands-on work where I can build something, break it, and learn how it behaves, from recovering deleted files to monitoring a live cloud system. I'm interested in digital forensics, incident response and SOC analysis. I'm looking for internship opportunities in both the Washington, D.C. and Charlotte areas.

---

## ⚠️ Disclaimer

All work in this repository was completed in controlled lab or personal cloud environments using authorized, simulated, or course-provided datasets. The honeypot configuration was intentionally insecure for research purposes and was shut down after the project. Do not replicate it on systems you do not own or without proper safeguards.

---

## 📬 Contact

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-link](https://linkedin.com/in/your-link)
- Email: your.email@example.com

---

© 2026 Keith Galway · Licensed under the [MIT License](./LICENSE)
