# AI-Internship
# AI Financial Document Analyser

This project is a **debugged and improved version** of the AI Financial Document Analyser system built using CrewAI. It analyses financial documents such as PDFs and DOCX files and generates a structured report with insights.

---

## Bugs Found & Fixes

During the debugging process, the following issues were identified and fixed:

| Bug Description | Original Issue | Fix Implemented |
|-----------------|----------------|----------------|
| App crashes on empty PDF input | No input validation for empty files | Added check to skip empty files and show a user-friendly message |
| Incorrect parsing of large documents | Memory overflow and parsing errors | Implemented chunk-wise processing to handle large documents |
| Concurrent requests fail | No queue system | Integrated Redis Queue (RQ) to handle multiple requests simultaneously |
| Missing dependencies | Missing required libraries | Updated `requirements.txt` with all necessary packages |
| API endpoint errors | API responses not consistent | Fixed API routing and response formatting |

> Replace these with the actual bugs you fixed in your project.

---

## Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/YourUsername/AI-Financial-Analyser.git
cd AI-Financial-Analyser
2. **Create a virtual environment**
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows
3. Install dependencies
pip install -r requirements.txt
4. Set up environment variables (if needed)
export OPENAI_API_KEY="your_api_key_here"

Usage Instructions
Run the analyser on a document:

python main.py --file sample_document.pdf
Command-line options:

--file      Path to input financial document (PDF/DOCX)
--output    Path to save analysis report
--verbose   Enable detailed logging
Example Output:

Analysis Complete:
- Total Transactions: 23
- Anomalies Detected: 2
- Summary report saved to output_report.json
API Documentation (if using Flask/FastAPI)
Base URL: http://localhost:5000

Endpoint	Method	Description	Request Body	Response
/analyze	POST	Analyse a financial file	file (PDF/DOCX)	JSON report with insights
/status	GET	Check system status	None	{"status":"running"}
Example Request:

curl -X POST http://localhost:5000/analyze \
  -F "file=@sample_document.pdf"
Example Response:

{
  "file_name": "sample_document.pdf",
  "total_transactions": 23,
  "anomalies_detected": 2,
  "summary": "All transactions verified successfully"
}
Optional Enhancements
Integrated Redis Queue (RQ) for handling concurrent requests.

Added database integration to store analysis results.

Improved error handling and logging.

Modularized code for easier maintenance and scalability.


