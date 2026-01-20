# Excel Cell Color–Based Data Extraction & Automated Reporting (KNIME)

This project implements a KNIME-based automation to extract and consolidate Excel records based on **cell fill color**, enabling reliable monthly reporting from manually maintained spreadsheets.

The workflow reads an existing Excel file, identifies rows where a specified column contains a particular **fill color**, extracts related fields from the same rows, and writes the filtered results into a new, structured Excel output. The solution is designed for repeatable, low-effort monthly execution.

## Key Features
- Reads Excel files updated manually on a daily basis
- Detects records based on **cell fill color** (not values or formulas)
- Extracts related columns from matching rows
- Supports changing color criteria month to month
- Groups and sorts output data using KNIME nodes
- Generates a clean Excel report as a new output file
- No manual copy-paste required

## Workflow Overview
1. Select input Excel file using KNIME configuration nodes
2. Use a Python Script node with `openpyxl` to:
   - Inspect cell fill colors
   - Match rows based on a configured RGB color
   - Extract required column values from matching rows
3. Convert extracted data into a structured KNIME table
4. Apply grouping and sorting using KNIME nodes
5. Write results to a new Excel output file

## Configuration (Monthly Changes)
To run the workflow for a new month, the user only needs to:
- Select the updated input Excel file
- Update the target fill color (RGB code) in the Python Script node
- Execute the workflow

No changes to the overall logic are required.

## Input Data
- Excel file maintained manually
- Color formatting applied using standard Excel “Fill Color”
- Column structure remains consistent across months

## Output
- New Excel file generated per run
- Contains only rows matching the specified color criteria
- Structured and sorted for reporting use

## Tools & Technologies
- KNIME Analytics Platform
- Python (openpyxl, pandas)
- Excel automation
- Flow variables and configuration nodes

## Notes
- Designed for operational, non-technical users
- Avoids reliance on fragile Excel formulas or macros
- Suitable for monthly reporting workflows where color-coding is used as a business marker