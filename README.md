# KoBo Toolbox Form‑Updater (Web‑Crawler)

## Overview
A Selenium‑based crawler that logs into a KoBo Toolbox instance, replaces an existing XLSForm with a new one, redeploys the form, and confirms the change. This automates the “replace‑form” workflow that the KoBo API does not expose.

## Why it matters
Humanitarian teams (e.g., Red Cross rescue crews) collect data offline at sea. Keeping the KoBo form up‑to‑date without manual clicks speeds up reporting and reduces errors.

## Setup
1. **Python ≥ 3.8** installed.  
2. **Firefox** (or Chrome) installed.  
3. **GeckoDriver** (or ChromeDriver) that matches your browser version.  
   *Simplest*: pip install webdriver-manager and let the script download it automatically.

`ash
# (optional) create a virtual environment
python -m venv venv
.\venv\Scripts\activate   # PowerShell; use env\Scripts\activate.bat in cmd

pip install -r requirements.txt
## Usage
Edit scripts/510_WebCrawler.py and replace the placeholders:

username = "YOUR_USERNAME"
password = "YOUR_PASSWORD"
old_form = "YOUR_FORM_ID"
new_form = "pathtomodified.xlsx"

Run the script:

python scripts/510_WebCrawler.py

The browser will launch, upload the XLSForm, redeploy, and close.

License
MIT – feel free to adapt for your own humanitarian projects. 
