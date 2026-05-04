# Test Automation

Automates translation checks against the PixelsSuite Singlish-to-Sinhala UI and writes results back to an Excel workbook.

## Requirements

- Python 3.10+ recommended
- Playwright (Chromium)
- openpyxl

## Setup

1) Create and activate a virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2) Install dependencies

```powershell
pip install playwright openpyxl
python -m playwright install chromium
```

## Excel Inputs

- Default workbook path: `test_automation/Assignment 1 - Test cases.xlsx`
- Default sheet name: ` Test cases` (note the leading space)
- Input column candidates (examples): `Singlish`, `Input`, `Test Input`
- Expected column candidates (examples): `Sinhala`, `Expected Output`
- Output columns will be created if missing: `Actual output`, `Status`

## Usage

Run with defaults:

```powershell
python test_automation.py
```

Specify a different workbook or sheet:

```powershell
python test_automation.py --excel "C:\path\to\cases.xlsx" --sheet "Test cases"
```

Headless mode:

```powershell
python test_automation.py --headless
```

## Common Options

- `--excel`: Path to the Excel file
- `--sheet`: Sheet name (defaults to ` Test cases`)
- `--header-row`: Header row index (1-based). Set to 0 to auto-detect (default)
- `--input-col`: Exact input column name
- `--expected-col`: Exact expected output column name
- `--actual-col`: Override output column name for actual output
- `--status-col`: Override output column name for status
- `--url`: Frontend URL (defaults to PixelsSuite chat-translator URL)
- `--output`: Output workbook path (defaults to input file)
- `--save-every`: Save every N processed rows
- `--wait-ms`: Delay after action before reading output
- `--retries`: Retries to read updated output
- `--retry-wait-ms`: Delay between retries
- `--type-delay-ms`: Per-character typing delay
- `--timeout-ms`: Playwright timeout
- `--slow-mo-ms`: Playwright slow-motion delay
- `--keep-open`: Keep browser open after run

## Notes

- The script updates the Excel file in place unless `--output` is provided.
- If the output does not change, the row is marked with `UI Error`.
