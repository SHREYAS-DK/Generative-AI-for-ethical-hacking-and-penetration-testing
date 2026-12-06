# 🔐 Generative AI for ethical hacking and penetration testing

**Developed by: Shreyas DK**

An AI-powered ethical hacking toolkit that integrates traditional penetration testing tools (Nmap, theHarvester, Subdomain Enumeration, and SQL Injection Testing) with Google Gemini AI for automated security analysis and report generation.

## 📌 Features

- ✅ **Nmap Scanner** – Performs port scanning and parses scan results.
- ✅ **theHarvester Integration** – Collects publicly available emails, subdomains, and host information.
- ✅ **Subdomain Enumeration** – Identifies subdomains using Sublist3r and custom scripts.
- ✅ **SQL Injection Tester** – Performs basic SQL injection vulnerability checks.
- ✅ **AI-Powered Analysis** – Uses Google Gemini API to analyze security scan results and generate insights.
- ✅ **PDF Security Reports** – Automatically generates professional security assessment reports.

## 📂 Project Structure

```text
geminiapi/
│── app.py
│── config.py
│── prompt_handler.py
│── report_generator.py
│── parse_nmap.py
│── run_nmap.py
│── run_harvester.py
│── run_subdomain_enum.py
│── run_sublist3r.py
│── run_sql_injection.py
│── sql_injection.py
│── subdomain_enum.py
│── requirements.txt
│── .env
│── *_output.*
│── security_report_*.pdf
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/SHREYAS-DK/Generative-AI-for-ethical-hacking-and-penetration-testing.git
cd Generative-AI-for-ethical-hacking-and-penetration-testing/geminiapi
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file inside the `geminiapi/` directory:

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

## 🚀 Usage

Run individual modules or execute the complete workflow through `app.py`.

### Nmap Scan

```bash
python run_nmap.py -t example.com
```

### theHarvester

```bash
python run_harvester.py -d example.com
```

### Subdomain Enumeration

```bash
python run_subdomain_enum.py -d example.com
python run_sublist3r.py -d example.com
```

### SQL Injection Testing

```bash
python run_sql_injection.py -u "http://authorized-test-target/vuln.php?id=1"
```

### AI-Powered Analysis

```bash
python prompt_handler.py
```

### Generate PDF Security Report

```bash
python report_generator.py
```

### Run Complete Workflow

```bash
python app.py
```

## 📊 Example Workflow

1. Perform Nmap scanning and information gathering.
2. Execute subdomain enumeration.
3. Collect publicly available information using theHarvester.
4. Analyze the collected results using Google Gemini AI.
5. Generate a PDF security assessment report.

## 🛠️ Technology Stack

- Python 3.9+
- Google Gemini API
- Nmap
- theHarvester
- Sublist3r
- ReportLab
- SQL Injection Testing Utilities

## ⚠️ Disclaimer

This toolkit is developed strictly for educational purposes and authorized security testing. Use it only against systems you own or have explicit permission to assess. Unauthorized testing is prohibited.

## 📜 License

MIT License

**Developed by Shreyas DK**
