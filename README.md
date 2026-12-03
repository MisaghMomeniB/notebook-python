# Python Desktop Notebook

A tabbed desktop text editor using PyQt5.

## Requirements

Python 3 with a graphical desktop; PyQt5 and fpdf.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/notebook-python.git
cd notebook-python
python -m venv .venv
# Activate the new environment before installing dependencies
pip install PyQt5 fpdf
cd src
python main.py
```

## Features and usage

Create tabs, open and save documents, search text, toggle bold/italic/underline, choose fonts, switch themes and export to PDF. The editor includes an auto-save mechanism.

## Project structure

src/main.py — editor and main window; src/styles/dark.css and light.css — theme styles.

## Limitations and operational notes

Create a fresh virtual environment instead of reusing the checked-in Windows environment. Verify formatting and character support in PDF exports before relying on them.

## Contributing

Open an issue with reproduction steps or submit a focused pull request describing the change and how it was validated. Follow the repository's existing licensing terms.
