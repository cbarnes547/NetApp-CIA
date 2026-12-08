# C.I.A. – Content Intelligence Analyzer

A Streamlit dashboard that scans uploaded files for personally identifiable information (PII) and flags potential data leaks.

Built by team **Four Horse Men** at the NC A&T hackathon (November 2025), where NetApp was one of the participating companies.

[Project slideshow](https://www.canva.com/design/DAG4ES5q9Rs/cmi3ffGT9ii2V0rixCb_bA/view?utm_content=DAG4ES5q9Rs&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hf193cf3090)

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [What gets detected](#what-gets-detected)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Team](#team)

## Features

- **Multi-file upload** with batch analysis
- **Parallel processing** using Python's `ProcessPoolExecutor`
- **File type identification** from file contents with Google's [Magika](https://github.com/google/magika)
- **PII detection** with regular expressions, including some Spanish-language labels
- **Language and encoding detection** for scanned text
- **Dashboard** showing total, flagged and safe files, and the percentage flagged
- **Detail views** with the matched patterns and a text preview
- **Quarantine view** that lists flagged files

## How it works

```
Upload in browser
      │
      ▼
Save to uploads/
      │
      ▼
classify_files_batch()  ── one task per file, run in parallel
      │
      ▼
analyze_single_file()
   1. Magika identifies the file type
   2. For .txt, .pdf and plain-text content:
        read the first 20,000 bytes
        detect encoding (chardet) and language (langdetect)
        match PII patterns
      │
      ▼
Results kept in Streamlit session state
      │
      ▼
Dashboard · File Analysis · Quarantine
```

A file is **flagged** if at least one pattern matches. Results last only for the current browser session.

## What gets detected

| Label | Looks for |
|---|---|
| `ssn_us` | US Social Security number format (`123-45-6789`) |
| `credit_card` | Visa, Mastercard, American Express and Discover numbers written without spaces |
| `bank_account` | Any run of 9–18 digits |
| `routing_account` | Words such as "Account", "Routing" or "ABA" |
| `email` | Email addresses |
| `phone` | Phone numbers |
| `ip_v4` | IPv4-style addresses |
| `dob` | Dates such as `01/31/2000` |
| `student_id` | IDs such as `S1234567` or `ID: 123456` |
| `password_label` | "password", "passwd", "pwd", "contraseña", "clave" |
| `spanish_cc_label` | "tarjeta", "número de tarjeta" |
| `spanish_ssn_label` | "NSS", "DNI", "cédula", "RUT" |
| `person_name` | Two capitalized words in a row |
| `address` | Street addresses ending in Street, Ave, Road and similar |

These are pattern matches, so a flag means "worth reviewing", not a confirmed leak.

## Tech stack

| Part | Tool |
|---|---|
| Language | Python |
| Web interface | Streamlit |
| Data tables | pandas |
| File type identification | Magika |
| Encoding detection | chardet |
| Language detection | langdetect, langcodes, language_data |

## Project structure

```
NetApp-CIA/
├── frontend/
│   └── app.py                # Streamlit interface
├── backend/
│   └── file_classifier.py    # File analysis and PII detection
├── requirements.txt
└── README.md
```

## Getting started

### Prerequisites

- [Python](https://www.python.org/downloads/) (tested with 3.13)
- [Git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/) with the Python extension (recommended)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/cbarnes547/NetApp-C.I.A..git NetApp-CIA
   cd NetApp-CIA
   ```
2. Create a virtual environment:
   ```bash
   python -m venv .venv
   ```
3. Activate it:
   ```bash
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1

   # macOS / Linux
   source .venv/bin/activate
   ```
4. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Run

From the project root:

```bash
python -m streamlit run frontend/app.py
```

The app opens at <http://localhost:8501>. Press `Ctrl+C` in the terminal to stop it.

## Usage

1. Open **File Analysis** in the sidebar.
2. Upload one or more files.
3. Review the **Flagged Files** and **Safe Files** lists.
4. Open **Dashboard** for totals or **Quarantine** for flagged files only.

To try it, create `sample.txt` with this fake data and upload it:

```
Employee John Smith, SSN 123-45-6789, email john@example.com, password: example123
```

It should be flagged for `person_name`, `ssn_us`, `email` and `password_label`.

**Use fake data only.** Uploaded files are saved unencrypted in `uploads/`, and previews show their contents.

## Troubleshooting

| Problem | Fix |
|---|---|
| `No module named 'backend'` | Check that the two Python files are in `frontend/` and `backend/` |
| `No module named ...` (other) | Activate the virtual environment and reinstall the requirements |
| Language shows "Unknown" for normal text | Run `pip install language_data` |
| PowerShell blocks activation | Run `Set-ExecutionPolicy -Scope Process RemoteSigned`, then activate again |

## Known limitations

- PDF text is not extracted. The raw file bytes are scanned, so PII in compressed PDFs is missed.
- Only the first 20,000 bytes of a file are scanned.
- Word, Excel, image and other non-text files are not scanned and appear as safe.
- With current Magika releases, "AI Category" shows "Unknown" and "AI Confidence" shows a fixed 99%.
- Broad patterns such as `person_name` and `bank_account` cause false positives.
- Files still in the uploader are analyzed again when the page reruns, which can create duplicate results.
- "Quarantine" is a filtered list; files are not moved or locked.
- The sidebar status indicators are static.
- Files with the same name overwrite each other in `uploads/`.

## Roadmap

- Extract text from PDF and Word files
- Read Magika's real label and score
- Validate card numbers and tighten broad patterns
- Prevent duplicate analysis
- Mask sensitive values in previews and delete uploads after scanning

## Team

**Four Horse Men**

- Chloe Barnes
- Ajani Davis
- Khalid Enahora
- Cameron Love