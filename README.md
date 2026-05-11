# 🔐 Data Pseudonymizer

> A local desktop application for Excel data pseudonymization before AI processing — built with privacy-first principles and GDPR compliance in mind.

---

## 📌 Background

Organizations increasingly use AI tools to analyze business data — customer records, service logs, operational datasets. However, sharing raw personal data with AI systems introduces serious privacy risks and potential GDPR violations.

This tool solves that problem by pseudonymizing sensitive columns in Excel files **locally**, before any data leaves the organization's environment.

---

## 🎯 What It Does

- Loads any Excel dataset (`.xlsx`)
- Automatically detects potentially sensitive columns (`name`, `phone`, `email`, `IMEI`, `address`, etc.)
- Lets the user review and adjust the selection interactively
- Generates consistent, reversible pseudonyms (`CUSTNAME_0001`, `PHONE_0001`, ...)
- Exports two files:
  - **AI-safe dataset** — pseudonymized, ready for AI processing
  - **Private mapping table** — for future re-identification and JOIN operations

---

## 🔒 Privacy & Security Principles

| Principle | Implementation |
|---|---|
| **100% local processing** | No internet connection required or used |
| **Data never leaves the machine** | All operations run offline |
| **Reversible pseudonymization** | Mapping table enables controlled re-identification |
| **User-controlled selection** | No column is pseudonymized without explicit confirmation |
| **Unique pseudonyms per column** | Column name used as prefix — no cross-column collisions |
| **Separated mapping layer** | Mapping file is exported separately and never included in AI workflows |

---

## 🛠️ Technical Stack

| Component | Technology |
|---|---|
| Language | Python 3.11+ |
| GUI | Tkinter (built-in, no dependencies) |
| Data processing | pandas + openpyxl |
| Packaging | PyInstaller (single `.exe`, no installation required) |
| Threading | Python `threading` (non-blocking UI during processing) |

---

## 🚀 How It Works

```
1. User opens DataPseudonymizer.exe (no Python required)
2. Selects input Excel file
3. Reviews auto-suggested sensitive columns
4. Adjusts selection if needed
5. Clicks "Pseudonymize & Save"
6. Receives two output files locally
```

### Pseudonymization Logic

```python
# Each column gets a unique prefix derived from its own name
# Same original value → always same pseudonym (consistency for analysis)
# Different columns → always different pseudonyms (no cross-column collisions)

Customer_Name  →  CUSTNAME_0001, CUSTNAME_0002 ...
Phone_Number   →  PHONENUM_0001, PHONENUM_0002 ...
IMEI           →  IMEI_0001,     IMEI_0002     ...
```

### Output Structure

```
input_data.xlsx
    ↓
pseudonymized_output.xlsx    ← share with AI systems ✅
mapping_table_PRIVATE.xlsx   ← keep local, never share ❌
```

---

## 📊 Example

**Before pseudonymization:**

| Customer_Name | Phone_Number | IMEI | Warranty_Status |
|---|---|---|---|
| Marko Petrov | 38970123456 | 354688090909090 | Active |
| Ana Ilieva | 38971234567 | 354688090909091 | Expired |
| Marko Petrov | 38970123456 | 354688090909092 | Active |

**After pseudonymization:**

| Customer_Name | Phone_Number | IMEI | Warranty_Status |
|---|---|---|---|
| CUSTNAME_0001 | PHONENUM_0001 | IMEI_0001 | Active |
| CUSTNAME_0002 | PHONENUM_0002 | IMEI_0002 | Expired |
| CUSTNAME_0001 | PHONENUM_0001 | IMEI_0003 | Active |

> Note: `CUSTNAME_0001` repeats intentionally — same customer, multiple records. This preserves analytical integrity (GROUP BY, COUNT, JOIN).

**Mapping table (private):**

| Source_Column | Original_Value | Pseudonymized_Value |
|---|---|---|
| Customer_Name | Marko Petrov | CUSTNAME_0001 |
| Customer_Name | Ana Ilieva | CUSTNAME_0002 |
| Phone_Number | 38970123456 | PHONENUM_0001 |

---

## 🖥️ Installation & Usage

### For end users (no Python required)

```
1. Download DataPseudonymizer.exe
2. Double-click to open
3. No installation needed
```

### For developers

```bash
# Clone the repository
git clone https://github.com/your-username/data-pseudonymizer.git
cd data-pseudonymizer

# Install dependencies
pip install pandas openpyxl pyinstaller

# Run directly
python pseudonymizer_app.py

# Build .exe
pyinstaller --onefile --windowed \
            --exclude-module=PyQt5 \
            --exclude-module=PySide6 \
            --name="DataPseudonymizer" \
            pseudonymizer_app.py
```

---

## 📁 Repository Structure

```
data-pseudonymizer/
│
├── pseudonymizer_app.py          # Main application (Tkinter GUI)
├── data_pseudonymization.ipynb   # Jupyter Notebook version (development/exploration)
├── requirements.txt              # Python dependencies
├── README.md                     # This file
│
└── dist/
    └── DataPseudonymizer.exe     # Packaged application (generated)
```

---

## 🔄 Future Improvements

- [ ] Progress bar with per-row percentage for large files
- [ ] Memory usage estimation before processing
- [ ] Support for `.csv` input files
- [ ] Batch processing of multiple files
- [ ] Encrypted mapping table export
- [ ] Audit log per processing session

---

## 💼 Use Cases

This tool is applicable in any domain where personal or sensitive data needs to be analyzed while maintaining privacy compliance:

- **Telecommunications** — customer records, device identifiers (IMEI), service logs
- **Energy & Utilities** — customer account data, metering records
- **Healthcare** — patient identifiers before AI-assisted analysis
- **Finance** — account numbers, transaction records
- **Retail** — loyalty program data, purchase history

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👤 Author

**Jordanco**
Electrical Engineer | Data Science | Python Developer
Skopje, Macedonia

*Built as a practical GDPR-compliance tool for real business use.*
