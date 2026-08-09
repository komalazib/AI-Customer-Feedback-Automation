# AI Customer Feedback Automation

## Overview
This project is a no-code AI automation workflow built using Make, Google Forms, Google Sheets, Google Gemini AI, and Gmail.
The workflow automatically processes customer feedback submitted through a Google Form and generates
a personalized response using Google Gemini AI.

## Workflow

Google Form
↓
Google Sheets
↓
Make - Watch New Rows
↓
Google Gemini AI
↓
Gmail - Send an Email

## Tools Used

- Google Forms
- Google Sheets
- Make
- Google Gemini AI
- Gmail

## How It Works

1. A customer submits the Google Form.
2. The response is automatically stored in Google Sheets.
3. Make detects the new row in Google Sheets.
4. The customer's feedback is sent to Google Gemini AI.
5. Gemini analyzes and categorizes the feedback.
6. Gemini generates a short summary and a professional response.
7. Make sends the generated response to the customer's email through Gmail.

## AI Processing

The Gemini AI step performs the following tasks:

- Classifies the feedback
- Generates a short summary
- Creates a polite and professional response

## Testing

The workflow was tested using multiple real Google Form submissions.
Each test confirmed that:

- The form response was added to Google Sheets.
- Make detected the new response.
- Gemini processed the feedback.
- Gmail successfully sent the generated response.

## Privacy Note

For privacy and security purposes, email addresses have been censored or blurred in the screenshots included in this repository.

## Author
Komal Azib
