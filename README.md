# Survey CSV → Excel Converter

Converts Qualtrics survey CSVs (Bristol West, Foremost, Farmers) into filtered Excel files.
Only records with **Strongly Disagree** or **Somewhat Disagree** effort scores are included.

---

## Project Structure

```
Converter/
├── app/
│   ├── main.py                  # FastAPI backend
│   ├── processors/
│   │   ├── utils.py             # Shared helpers (date parsing, styling)
│   │   ├── bw_mobile.py         # Bristol West Mobile processor
│   │   ├── bw_web.py            # Bristol West Web processor
│   │   ├── foremost_web.py      # Foremost Web processor
│   │   ├── foremost_mobile.py   # Foremost Mobile processor
│   │   ├── farmers_mobile.py    # Farmers Mobile processor
│   │   ├── farmers_web.py       # Farmers Web processor
│   │   └── __init__.py
│   ├── static/
│   │   ├── css/style.css
│   │   └── js/app.js
│   ├── templates/
│   │   └── index.html
│   ├── uploads/                 # Temp upload folder (auto-created)
│   └── outputs/                 # Generated Excel files (auto-created)
├── requirements.txt
├── run.bat                      # One-click setup + run (Windows)
└── README.md
```

---

## Setup & Run

### Option 1 — One-click (Windows)

Double-click `run.bat`. It will:
1. Create a virtual environment (`venv`)
2. Install all dependencies
3. Start the server at `http://127.0.0.1:8000`

---

### Option 2 — Manual

**Step 1 — Create virtual environment**
```bash
python -m venv venv
```

**Step 2 — Activate it**

Windows:
```bash
venv\Scripts\activate
```

macOS/Linux:
```bash
source venv/bin/activate
```

**Step 3 — Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 4 — Start the server**
```bash
cd Converter
cd app
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

**Step 5 — Open in browser**
```
http://127.0.0.1:8000
```

---

## How to Use

1. Open `http://127.0.0.1:8000` in your browser
2. Upload one or more CSV files in the 2×3 grid (each slot is for a specific survey)
3. Click **⚙ Process All**
4. Download each converted Excel file using the individual **⬇ Download** buttons

---

## Filter Logic

| Survey | Effort Column | Filter Values |
|---|---|---|
| BW Mobile | col 18 — Q2 (text) | Strongly disagree, Somewhat disagree |
| BW Web | col 63 — Q1 CES labeled | Strongly disagree, Somewhat disagree |
| Foremost Web | col 16 — Q1_1 (numeric 1–7) | 1, 2 → Strongly disagree · 3 → Somewhat disagree |
| Foremost Mobile | col 16 — effortScore (numeric 1–7) | 1, 2 → Strongly disagree · 3 → Somewhat disagree |
| Farmers Mobile | col 21 — Q1_CES (text) | Strongly disagree, Somewhat disagree |
| Farmers Web | col 43 — CES (text) | Strongly disagree, Somewhat disagree |

---

## Excel Output Format

- Header row filled with **blue (#8EA9DB)**
- Headers left-aligned, Start Date column right-aligned
- All cells have thin borders
- Date format: `MM/DD/YYYY HH:MM`
- Dates adjusted: BW surveys −8 h offset · Foremost/Farmers −7 h offset

---

## Requirements

- Python 3.10+
- See `requirements.txt` for packages
