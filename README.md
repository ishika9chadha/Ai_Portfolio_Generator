## AI-Assisted Resume Portfolio Generator

## Project Overview
This project converts a resume stored in resume.txt into a structured personal portfolio webpage.

The project uses the Gemini API to extract information from the resume and then uses an HTML template and CSS to generate portfolio.html.

## Technologies Used
- Python
- Gemini API
- JSON
- Pydantic
- Jinja2
- HTML
- CSS

## Project Workflow
resume.txt → Python validation and cleaning → Gemini API → structured JSON → Pydantic validation → template.html + style.css → portfolio.html

The sample resume.txt contains a sample student's resume. To generate a portfolio for another student, replace the contents of resume.txt and run the program again.

## Setup
Step 1: Install Python
Install Python 3.10 or a newer version.

Step 2: Install the required packages
Open the terminal in the project folder and run:
pip install -r requirements.txt

Step 3: Add the Gemini API key
Create a .env file in the project folder.
Add: GEMINI_API_KEY=your_gemini_api_key

## How to Run
Put the resume information in resume.txt.

Open the terminal in the project folder.

Run:
python main.py

The final portfolio.html file is created.

Open portfolio.html in a web browser to view the portfolio.

## Limitations
A valid Gemini API key is required.

The project depends on Gemini API availability.

The program uses the resume provided in resume.txt as its input.

The generated portfolio should be checked against the original resume before final use.

The project generates the portfolio locally as portfolio.html.

## Testing Results
The project was tested by running: python main.py

The generated portfolio.html was opened in a web browser and checked to verify that the portfolio was generated from the information in resume.txt.