## oh-sheet CLI

A minimal command‑line tool to interact with Google Sheets using a Google Cloud service account.

### 1) Prerequisites
- Python 3.9+
- A Google Cloud project with the Google Sheets API enabled
- A Service Account with a JSON key

### 2) Setup Google credentials
1. In Google Cloud Console, enable the "Google Sheets API" for your project.
2. Create a Service Account and make a JSON key. Download it.
3. Save the JSON in this repo, e.g. `credentials/service_account.json`.
4. Share any target spreadsheet with the service account's email as Editor.

Export the path or pass it to the CLI:
```bash
# Option A: environment variable (recommended)
export GOOGLE_APPLICATION_CREDENTIALS=credentials/service_account.json

# Option B: pass via flag (explicit)
./oh-sheet --credentials credentials/service_account.json read --spreadsheet SPREADSHEET_ID --tab 'Sheet1' --range 'A1:B2'

# Option C: contexts (recommended for multiple accounts)
./oh-sheet auth contexts add --name default --credentials credentials/service_account.json
./oh-sheet auth contexts use --name default
./oh-sheet auth whoami
./oh-sheet read --spreadsheet SPREADSHEET_ID --tab 'Sheet1' --range 'A1:B2'
```

### 3) Install dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

### 4) Usage
Get help:
```bash
./oh-sheet -h
./oh-sheet read -h
./oh-sheet auth contexts -h
```

Read values (CSV output by default):
```bash
./oh-sheet read --spreadsheet 'https://docs.google.com/spreadsheets/d/XYZ123/edit' --tab 'Sheet1' --range 'A1:C5'
./oh-sheet read --spreadsheet 'XYZ123' --tab 'Sheet1' --range 'A1:C5' --format json
```

Append rows:
```bash
# Using repeated --values (one row each)
./oh-sheet append --spreadsheet XYZ123 --tab 'Sheet1' --range 'A1' \
  --values 'Alice,24,Engineer' \
  --values 'Bob,32,Designer'

# Using JSON
./oh-sheet append --spreadsheet XYZ123 --tab 'Sheet1' --range 'A1' \
  --values-json '[["Alice",24,"Engineer"],["Bob",32,"Designer"]]'
```

Update (overwrite) a range:
```bash
./oh-sheet update --spreadsheet XYZ123 --tab 'Sheet1' --range 'A1:C2' \
  --values 'Name,Age,Role' \
  --values 'Alice,24,Engineer'
```

Clear a range:
```bash
./oh-sheet clear --spreadsheet XYZ123 --tab 'Sheet1' --range 'A1:C100'
```

Create a new spreadsheet (requires Drive scope; already included):
```bash
./oh-sheet create --title 'My New Sheet' --sheet 'Data'
# Prints: {"ok": true, "spreadsheetId": "..."}
```

### Notes
- If you pass a full spreadsheet URL, the tool extracts the ID automatically.
- Default `--input-option` is `USER_ENTERED` so numbers, dates, and formulas behave like typing in the UI. Use `RAW` to write exact strings.
- If you see a permissions error, confirm the target spreadsheet is shared with the service account's email.
