# IT3040 – ITPM Assignment 1

Registration No: IT23563964 | Name: Lakvindu K L C | Group: WD 1.2

## Transliteration Accuracy Testing – Option 1

This project automates the testing of the **Chat Sinhala transliteration** function available at [https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator). It evaluates how accurately the application converts chat-style Singlish input into Sinhala output using Playwright browser automation.

---

## Prerequisites

Before running the project, make sure the following are installed on your machine:

- **Python 3.11 or 3.12** — Download from [https://www.python.org/downloads/](https://www.python.org/downloads/)
- **Google Chrome** (recommended) — The script uses Chromium by default but Chrome is preferred

---

## Installation

Open **Command Prompt** and run the following commands one by one:

### 1. Upgrade pip

```
pip install -U pip
```

### 2. Install required Python packages

```
pip install playwright openpyxl
```

### 3. Install Playwright browsers

```
playwright install
```

This downloads the browser engines (Chromium, Firefox, WebKit) needed for automation.

---

## How to Run the Tests

### Step 1 — Navigate to the project folder

```
cd /d D:\test_automation
```

> Replace `D:\test_automation` with the actual path where you extracted the project.

### Step 2 — Make sure the Excel file is closed

The script writes results directly into the Excel file. If the file is open in Microsoft Excel at the same time, the save will fail. **Close it before running.**

### Step 3 — Run the automation script

```
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --input-col "Input" --expected-col "Expected output" --actual-col "Actual output " --status-col "Status" --wait-ms 8000 --type-delay-ms 100 --slow-mo-ms 300 --save-every 1
```

---

## Test Case Coverage

The 50 test cases cover all 24 Singlish input types defined in Appendix 1 of the assignment, with at least 2 test cases per type:

1. Question forms
2. Command forms
3. Greetings
4. Requests
5. Responses
6. Repeated words
7. Inputs with punctuation marks
8. Romanization / Spelling variants
9. Isolated English word insertions in Singlish
10. Multi-word English phrases in Singlish
11. English digital terms in Singlish
12. Platform/App names in Singlish
13. English abbreviations/acronyms in Singlish
14. English clipped forms in Singlish
15. Place names embedded in Singlish
16. Person names embedded in Singlish
17. Inputs with numbers and numeric suffixes
18. Inputs with currency
19. Inputs with time formats
20. Inputs with dates
21. Inputs with units of measurement
22. Inputs with slang and casual phrasing
23. Online identifiers in Singlish
24. Inputs containing emojis

---

## Expected Output

After the script finishes, you should see output similar to this in Command Prompt:

```
Starting Frontend-Only test with 50 rows...
Frontend loaded successfully.
Testing [Row 2]: kohomada wadee karanna inne
  -> FAIL
Testing [Row 3]: ai eya awe naththe mechchara wela gihillath?
  -> FAIL
Testing [Row 4]: potha methanin wena thanakata aran yanna.
  -> FAIL
...
Test completed. Results saved to Assignment 1 - Test cases.xlsx
```

All 50 test cases are expected to show **FAIL** as they are specifically chosen scenarios where the application produces incorrect transliterations.
