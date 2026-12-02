# Keith Galway – Cybersecurity Portfolio

Digital forensics, incident response, and cloud security monitoring projects from my cybersecurity coursework at Lenoir-Rhyne University.

---

## Quick Links

- [Professional Introduction](#professional-introduction)
- [Technical Skills](#technical-skills)
- [Projects and Labs](#projects-and-labs)
- [Professional Development](#professional-development)
- [Reflection and Career Goals](#reflection-and-career-goals)
- [Contact](#contact)

---

## Professional Introduction

I'm a junior at Lenoir-Rhyne University majoring in cybersecurity. I enjoy hands-on work where I can build something, break it, and learn how it behaves, from recovering deleted files to monitoring a live cloud system. I'm interested in digital forensics, incident response and SOC analysis. I'm looking for internship opportunities in both the Washington, D.C. and Charlotte areas.

**Relevant coursework:** Information Technology (CSC 175) · Ethical Issues in Information Technology (CSC 210) · Cyber Crime & Governance (CSC 217) · Network & System Security (CSC 227) · Cyber Forensics (CSC 317) · Database Management (CSC 350)

---

## Technical Skills

Every tool listed below is one I have used in a course project.

| Category | Tool / Skill | My experience |
|---|---|---|
| **Digital Forensics** | FTK Imager | Created a logical forensic image of a folder and an E01 image of a volume, and verified images by comparing MD5 hashes |
| | Autopsy | Built cases from disk images, carved deleted JPG files from unallocated space, and analyzed Windows artifacts (user accounts, USB history, LNK files, prefetch, web history, file metadata, Recycle Bin) |
| | HxD (hex editor) | Edited file headers and data at the byte level, saved original bytes, and restored a missing file fragment with paste-write |
| | Techniques | Forensic imaging, hash verification, file carving, data recovery, timeline reconstruction, artifact interpretation |
| **Cloud & Security Monitoring** | Microsoft Azure | Deployed a resource group, virtual network, Windows 11 virtual machine, public IP, and network security group |
| | Microsoft Sentinel / Log Analytics | Created a Log Analytics workspace, connected a VM using the Windows Security Events connector and Microsoft Monitoring Agent, and confirmed logs were arriving |
| | Kusto Query Language (KQL) | Ran basic queries against the SecurityEvent table to review collected logs |
| **Network Security** | Network security groups and Windows Defender Firewall | Configured inbound rules and firewall settings, intentionally permissive for a honeypot |
| | Connectivity testing | Used ping to confirm a cloud VM was reachable |
| **Security Analysis** | Evidence interpretation | Built timelines from multiple artifacts and identified what the evidence does and does not prove |

---

## Projects and Labs

### Featured Project: Azure Honeypot with Microsoft Sentinel
*Network & System Security (CSC 227)*

**Objective:** Build a honeypot in Microsoft Azure to attract attacker activity and monitor it through a SIEM.

**Tools:** Microsoft Azure, Microsoft Sentinel, Log Analytics, KQL, Windows 11, Windows Defender Firewall

**Approach:**
1. Created a resource group and virtual network in East US.
2. Deployed a Windows 11 VM named `CORP-NET`, named to look like a real corporate system rather than a honeypot.
3. Intentionally weakened the VM by disabling Windows Defender Firewall and adding a network security group rule allowing all inbound traffic.
4. Created a Log Analytics workspace and connected it to Microsoft Sentinel using the Windows Security Events connector and the Microsoft Monitoring Agent.
5. Confirmed log collection by querying the `SecurityEvent` table with KQL.

**Findings:** The VM ran for a little over 4 hours without receiving attack traffic, and I shut it down when my free account credits ended. Logs from the VM were successfully collected in Sentinel. If attacks had occurred, the plan was to extract failed login attempts and attacker IP addresses into a spreadsheet, upload it as a Sentinel Watchlist, and build a workbook with a map of where the attacks came from.

**Skills developed:** Deploying and configuring Azure resources, understanding how security events flow from a VM to a SIEM, and the basics of querying logs for suspicious activity such as failed logins.

📄 [Full project presentation](./KGCSFinal/KGCSFinal.pdf)

---

### Forensic Artifact Analysis
*Cyber Forensics (CSC 317)*

**Objective:** Investigate a Windows disk image to determine whether a spreadsheet, `m57biz.xls`, was copied to a USB device.

**Tools:** Autopsy

**Approach:** Loaded the disk image, identified user accounts, then examined USB device history, Recent Documents (LNK files), Run Programs (prefetch), web history and downloads, spreadsheet metadata, deleted files, and the Recycle Bin. I combined the results into a single timeline.

**Findings:** On July 19, 2008, a USB flash disk was recorded as connected at 21:26. Excel ran at 21:27, the related LNK file was accessed at 21:27, and the spreadsheet's metadata shows activity at 21:28. Web history, downloads, deleted files, and the Recycle Bin held nothing relevant. The artifacts form a consistent sequence, but none confirms the file was copied to the USB device.

**Skills developed:** Interpreting Windows artifacts, building a timeline from multiple sources, and recognizing that a single artifact cannot establish intent. Timestamps can be altered, and automated processes create artifacts too, so conclusions need corroboration.

📄 [Full report](./forensic-artifcats/Forensic_Artifact_Analysis_Report.pdf)

---

### File Carving: Recovering a Deleted JPG
*Cyber Forensics (CSC 317)*

**Objective:** Show that a permanently deleted image can be recovered by carving unallocated space.

**Tools:** FTK Imager, Autopsy

**Approach:** Created a folder, added an image, and deleted it. I then created a forensic image of the volume, verified its MD5 hash, loaded it into Autopsy, and configured file carving for JPG files.

**Findings:** The deleted image was recovered from unallocated space and confirmed both visually and by its JPEG header in hex view.

**Skills developed:** Forensic imaging, hash verification, and file carving. Deleted data often remains in unallocated space (disk space the file system marks as free), and file signatures (unique byte patterns at the start of a file) make it possible to find and rebuild it.

📄 [Full report](./file-carving/Lab3_File_Carving_Report.pdf)

---

### Overwriting and Fragmentation
*Cyber Forensics (CSC 317)*

**Objective:** See how data damage, overwriting, and fragmentation affect file recovery.

**Tools:** HxD, Autopsy

**Approach:**
- *Overwrite demo:* Made three copies of one image, edited data in the middle of one, zeroed the header of another, and compared all three, including in Autopsy.
- *Fragmentation demo:* Removed a section of a JPG, saved the original bytes to a separate file, and restored them with paste-write.

**Findings:** Damage in the middle of the file caused only minor visual degradation, while a zeroed header stopped the file from opening at all. The fragmented image displayed as corrupted until the original bytes were restored, after which it displayed normally.

**Skills developed:** Hex editing and understanding why file headers matter. Fragmentation is an organization problem, so the data is still there but scattered. Overwriting destroys data, and once new data replaces old data it cannot be recovered.

📄 [Full report](./overwrite-fragmentation/Lab4_Overwriting_and_Fragmentation_Report.pdf)

---

### Forensic Imaging with FTK Imager
*Cyber Forensics (CSC 317)*

**Objective:** Create a forensic image of a source folder and store it separately from the original files.

**Tools:** FTK Imager

**Approach:** Created source and destination folders, added the source to the FTK Imager evidence tree, created the image with verification enabled, and confirmed the image file in the destination folder.

**Findings:** The image was created successfully and saved in a separate evidence folder.

**Skills developed:** The basic evidence-preservation workflow: image first, verify, and analyze the copy rather than the original.

📄 [Full report](./forensic-imaging/Forensic_Imaging_Report.pdf)

---

## Professional Development

I have not completed any certifications yet. These are the two I plan to pursue:

- **CompTIA Security+:** An industry-recognized entry-level security certification that covers core topics such as threats, network security, and incident response. It is commonly listed in job postings for internships and entry-level security roles, including government-contractor work in the Washington, D.C. area, so it fits the roles I'm targeting.
- **Hugging Face AI Agents certification:** AI agents are increasingly part of both security tooling and the systems defenders have to protect. I want to understand how they work, and how they could be used in areas like SOC analysis.

---

## Reflection and Career Goals

**Which technical skills have I improved the most?**
File carving, forensic imaging, and Windows artifact analysis. At the start of the course these were new to me. By the end I could create and verify a forensic image, recover a deleted file from unallocated space, and build a timeline from several Windows artifacts.

**Which project am I most proud of?**
The Azure honeypot. It gave me a taste of what real cybersecurity work looks like: building an environment, collecting logs, and monitoring it in a SIEM. It was the most interesting and fun project I have done, and it made me more interested in cybersecurity than ever.

**What areas would I like to explore further?**
Digital forensics, incident response, and SOC analysis, along with cloud security monitoring. I'd also like to rerun the honeypot long enough to capture real attack data and finish the Watchlist and attack map I planned.

**What skills do I still need to develop, and how will I do it?**
I want to strengthen my work with SIEM tools and log analysis, and learn to analyze network traffic. My plan is to study for Security+, rebuild and extend the honeypot, and practice on more public forensic case images.

---

## Disclaimer

All work in this repository was completed in controlled lab or personal cloud environments using authorized, simulated, or course-provided datasets. The honeypot configuration was intentionally insecure for research purposes and was shut down after the project. Do not replicate it on systems you do not own or without proper safeguards.

---

## Repository Structure

```
Keith-Galway-Portfolio/
├── README.md
├── forensic-imaging/
│   └── Forensic_Imaging_Report.pdf
├── file-carving/
│   └── Lab3_File_Carving_Report.pdf
├── overwrite-fragmentation/
│   └── Lab4_Overwriting_and_Fragmentation_Report.pdf
├── forensic-artifcats/
│   └── Forensic_Artifact_Analysis_Report.pdf
└── KGCSFinal/
    └── KGCSFinal.pdf
```

---

## Contact

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-link](https://linkedin.com/in/your-link)
- Email: your.email@example.com

---

© 2026 Keith Galway. All rights reserved.
