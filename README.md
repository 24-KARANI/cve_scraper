# CVE Vulnerability Scraper 🛡️

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Selenium](https://img.shields.io/badge/Selenium-4.0%2B-orange)
![MongoDB](https://img.shields.io/badge/MongoDB-5.0%2B-green)

Automated tool that scrapes newly published CVEs (Common Vulnerabilities and Exposures) from [CVEDetails.com](https://www.cvedetails.com) and stores them in MongoDB with duplicate prevention.

## Key Features ✨

- **Daily CVE Monitoring**: Automatically fetches vulnerabilities published in the last 24 hours
- **Structured Data Extraction**: Captures CVE ID, CVSS score, publish date, and description
- **Duplicate Prevention**: MongoDB-backed storage with existence checking
- **Headless Browser**: Uses Selenium with Chrome for reliable scraping
- **Flexible Output**: Stores data in MongoDB (with optional CSV export)

## Data Collected 📊

| Field         | Description                          | Example                    |
|---------------|--------------------------------------|----------------------------|
| `cve_id`      | Unique CVE identifier                | CVE-2023-32456            |
| `cvss`        | Severity score (0-10)                | 7.8                       |
| `cve_pd`      | Publish date                         | 2023-08-20                |
| `cve_summary` | Vulnerability description            | Buffer overflow in...      |

## Technical Implementation 🛠️

```python
from selenium import webdriver
from pymongo import MongoClient

# Configures ChromeDriver in incognito mode
# Scrapes CVEDetails.com for new vulnerabilities
# Stores in MongoDB with duplicate checking

Setup Guide 🚀
Prerequisites
Install ChromeDriver:

bash
# Windows (via Chocolatey)
choco install chromedriver

# MacOS (via Homebrew)
brew install --cask chromedriver
Install Python dependencies:

bash
pip install selenium pymongo pandas
Configuration
Set your ChromeDriver path in the script:

python
chromedriver_path = 'path/to/your/chromedriver'
(Optional) Configure MongoDB connection:

python
client = MongoClient('mongodb://your_connection_string')
Execution
bash
python cve_scraper.py
Database Schema 🗃️
javascript
{
  "_id": ObjectId,
  "cve_id": String,      // "CVE-2023-12345"
  "cvss": String,        // "8.2"
  "cve_pd": String,      // "2023-08-20"
  "cve_summary": String  // Vulnerability description
}
Ethical Considerations ⚖️
This tool scrapes only publicly available CVE data

Respect robots.txt and website terms of service

Consider adding delays between requests

Recommended to run once daily (not continuous scraping)
