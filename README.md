# ER-EIS-Data-Processing
Python script for processing ER-EIS measurement data and calculating DOS from EC-Lab text files

# ER-EIS Data Processing

This repository contains a Python script for processing ER-EIS measurement data exported from EC-Lab text files.

## Features
- Reads `.txt` data files
- Converts measurement columns into numeric format
- Removes invalid rows
- Calculates `Ket`
- Converts the energy axis to vacuum scale
- Calculates DOS in `cm^-3 eV^-1`
- Exports processed data to Excel

## Requirements
- Python 3
- pandas
- openpyxl

## Usage
Update the input file path in the script and run:

```bash
python er_eis_processing.py
