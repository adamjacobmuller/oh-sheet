## High‑impact additions for `oh-sheet`

The items below are practical, high‑ROI expansions of the Google Sheets API surface, with suggested CLI shapes for fast adoption.

### Data operations
- **insert/delete rows/columns**: modify grid size and layout
```bash
# Insert 5 rows before row 2
./oh-sheet rows insert --spreadsheet "$ID" --tab "Data" --start 2 --count 5
# Delete 3 columns starting at column B
./oh-sheet cols delete --spreadsheet "$ID" --tab "Data" --start B --count 3
```
- **move rows/columns**: reorder blocks
```bash
./oh-sheet rows move --spreadsheet "$ID" --tab "Data" --start 10 --count 5 --to 2
./oh-sheet cols move --spreadsheet "$ID" --tab "Data" --start C --count 1 --to A
```
- **freeze rows/columns**: improve UX for headers
```bash
./oh-sheet freeze --spreadsheet "$ID" --tab "Data" --rows 1 --cols 1
```
- **hide/unhide rows/columns**: focus views
```bash
./oh-sheet rows hide   --spreadsheet "$ID" --tab "Data" --start 2 --count 100
./oh-sheet rows unhide --spreadsheet "$ID" --tab "Data" --start 2 --count 100
```
- **batch read/write**: fewer API calls for multiple ranges
```bash
./oh-sheet read-batch --spreadsheet "$ID" --tab "Data" --ranges A1:C10 --ranges E1:E50 --format json
./oh-sheet update-batch --spreadsheet "$ID" --tab "Data" --body ./updates.json
```
- **find/replace**: scoped to range/tab/sheet
```bash
./oh-sheet find --spreadsheet "$ID" --tab "Data" --query "foo" --match-case
./oh-sheet replace --spreadsheet "$ID" --tab "Data" --query "foo" --replace-with "bar" --all
```
- **named ranges**: create/list/delete; target by name
```bash
./oh-sheet names add --spreadsheet "$ID" --tab "Data" --name "Sales2025" --range A2:D100
./oh-sheet names list --spreadsheet "$ID"
./oh-sheet names delete --spreadsheet "$ID" --name "Sales2025"
```

### Formatting
- **cell formats**: number/date formats, fonts, colors, alignment
```bash
./oh-sheet format set --spreadsheet "$ID" --tab "Data" --range A2:D100 \
  --number-format "CURRENCY" --bold --bg "#FFF8E1" --align center
```
- **borders/merge/unmerge**
```bash
./oh-sheet borders set --spreadsheet "$ID" --tab "Data" --range A1:D5 --style SOLID --color "#E0E0E0"
./oh-sheet merge cells --spreadsheet "$ID" --tab "Data" --range A1:B1 --merge-type MERGE_ALL
./oh-sheet merge unmerge --spreadsheet "$ID" --tab "Data" --range A1:B1
```
- **conditional formatting**: color scales, rules, custom formulas
```bash
./oh-sheet condfmt add --spreadsheet "$ID" --tab "Data" --range C2:C200 --rule \
  'type=GT,threshold=100,color=#E8F5E9'  # simple rule example
```

### Data quality
- **data validation**: dropdowns, number/date rules
```bash
./oh-sheet validate set --spreadsheet "$ID" --tab "Data" --range B2:B100 \
  --type LIST --values "Open,Closed,Pending"
./oh-sheet validate clear --spreadsheet "$ID" --tab "Data" --range B2:B100
```
- **protected ranges/tabs**: lock editing with allowed editors
```bash
./oh-sheet protect range  --spreadsheet "$ID" --tab "Data" --range A1:D100 --description "Lock totals" --editors alice@example.com
./oh-sheet protect sheet  --spreadsheet "$ID" --tab "Config" --description "Do not edit"
./oh-sheet protect clear  --spreadsheet "$ID" --id 123456
```
- **filters & filter views**: create/update/delete
```bash
./oh-sheet filter set --spreadsheet "$ID" --tab "Data" --range A1:D100 --column C --condition GT --value 100
./oh-sheet filter view add --spreadsheet "$ID" --tab "Data" --name "High Value" --config ./filter.json
```

### Analysis & visualization
- **pivot tables**: basic pivot creation
```bash
./oh-sheet pivot add --spreadsheet "$ID" --tab "Pivot" --source "Data!A1:D100" \
  --rows Category --values Amount:SUM
```
- **charts**: embed simple charts (line/bar/pie)
```bash
./oh-sheet chart add --spreadsheet "$ID" --tab "Data" --type LINE --range A1:D20 --pos A25
```

### Tabs (sheets)
- **reorder**: move position
```bash
./oh-sheet tabs reorder --spreadsheet "$ID" --tab "Data" --index 0
```
- **hide/unhide**: control visibility; **color**: set tab color
```bash
./oh-sheet tabs hide   --spreadsheet "$ID" --tab "Archive"
./oh-sheet tabs unhide --spreadsheet "$ID" --tab "Archive"
./oh-sheet tabs color  --spreadsheet "$ID" --tab "Data" --color "#2196F3"
```
- **copy to another spreadsheet**
```bash
./oh-sheet tabs copy --spreadsheet "$ID" --tab "Report" --to-spreadsheet "$OTHER_ID"
```

### Import/export
- **import CSV/TSV to range**
```bash
./oh-sheet import csv --spreadsheet "$ID" --tab "Data" --range A1 --file ./data.csv --input-option RAW
```
- **export range/tab to CSV/TSV**
```bash
./oh-sheet export csv --spreadsheet "$ID" --tab "Data" --range A1:D500 > export.csv
```
- **header‑mapped JSON**: read/write by column names
```bash
./oh-sheet json read  --spreadsheet "$ID" --tab "Data" --range A1:D500 --key Name
./oh-sheet json write --spreadsheet "$ID" --tab "Data" --range A1 --file ./rows.json
```

### Auth & sharing (optional)
- **OAuth user auth**: support user login flows in addition to service accounts
```bash
./oh-sheet auth login   # launches local OAuth flow and stores tokens
./oh-sheet auth logout
```
- **Drive permissions**: grant/revoke Viewer/Editor programmatically
```bash
./oh-sheet share add    --spreadsheet "$ID" --role writer --email bob@example.com
./oh-sheet share remove --spreadsheet "$ID" --email bob@example.com
```

### Ergonomics
- **dry‑run mode**: print requests without sending
```bash
./oh-sheet rows delete --spreadsheet "$ID" --tab "Data" --start 2 --count 10 --dry-run
```
- **output controls**: `--quiet`, `--only values`, `--pretty`
- **error surfaces**: clearer API errors with actionable tips

Notes:
- Many of the above use `spreadsheets.batchUpdate` under the hood.
- Colors use 6‑digit hex; CLI converts to Sheets RGB.
- All commands continue to accept `--credentials` or the `GOOGLE_APPLICATION_CREDENTIALS` env var.
