

# 📊 Project: Automated Security Scan Reports

This repository serves as a centralized collection of security scan reports generated using various open-source **Static Application Security Testing (SAST)** tools. The primary goal is to **demonstrate the capabilities and outputs** of these tools across different codebases, with results formatted in a **machine-readable JSON format** for further processing and analysis.

---

## 🎯 Objective

These scans were conducted as part of an academic or professional initiative to **evaluate the effectiveness** of the following security tools:

| Tool                    | Purpose                           |
| ----------------------- | --------------------------------- |
| **MobSF Scan**          | Mobile application security (APK) |
| **ShiftLeft SAST**      | General-purpose SAST (Python)     |
| **DeepSource Globstar** | Source code analysis (JavaScript) |
| **Libsast**             | Semantic pattern matching (Java)  |

The structured JSON output is designed for easy ingestion into databases or visualization platforms for trend analysis, reporting, and auditing.

---

## 📁 Repository Structure

The reports are organized into subfolders based on the **programming language** of the scanned projects.

| Report File                       | Tool Used           | Target Language |
| --------------------------------- | ------------------- | --------------- |
| `mobsf_scan_report.json`          | MobSF Scan          | Android (APK)   |
| `shiftleft_sast_report.json`      | ShiftLeft SAST      | Python          |
| `deepsource_globstar_report.json` | DeepSource Globstar | JavaScript      |
| `libsast_report.json`             | Libsast             | Java            |

---

## 📤 Export to Sheets

The JSON files can be easily transformed and exported into tools like **Google Sheets**, **Excel**, or a database for visualization, dashboards, or further inspection.

---

## 🧾 JSON Output Explained

Each report follows a **consistent JSON schema** that allows both a high-level and in-depth understanding of each vulnerability.

### Example Structure:

```json
{
  "description": "{\"id\": \"GHSA-cxww-7g56-2vh6\", \"severity\": \"HIGH\", \"cvss_score\": \"7.3\", ...}",
  "severity": "LOW",
  "path": "N/A",
  "code_snippet": "N/A"
}
```

### Field Descriptions:

| Field          | Description                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| `description`  | A stringified JSON object containing **detailed metadata**, such as CVE/GHSA ID, severity, CVSS score, and more. |
| `severity`     | High-level severity classification (e.g., LOW, MEDIUM, HIGH).                                                    |
| `path`         | File path or location of the issue within the codebase (if applicable).                                          |
| `code_snippet` | A snippet of the affected code (if available).                                                                   |

This dual-layered approach—quick metadata + deep details—supports both automated ingestion and human inspection.

---

## 📌 Notes

* All scan results are **read-only** and meant for **demonstration or analysis purposes**.
* These tools were applied to **open-source** or **academic projects**, ensuring compliance and reproducibility.
