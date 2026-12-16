# Medical Document Intelligence & Workflow Automation

An n8n portfolio project that automates medical-document intake,
validation, AI text extraction, classification, and human-review
routing.

> **Demo only:** This project uses synthetic documents and sample data.
> It is not intended for real patient records, clinical decisions, or
> production healthcare use.

## Overview


Users upload PDF, JPG/JPEG, or PNG documents through an n8n form. The
workflow validates file type and size, checks for duplicates using
SHA-256, stores the original file in Google Drive, extracts readable
text with Google Gemini, classifies the document, and saves the results
in Google Sheets.

Documents with a classification confidence score below **0.85** are
routed for human review. A reviewer submits a decision through an n8n
form; the workflow updates the document record and sends an email
notification.

## Features

-   n8n form-based document intake.
-   PDF, JPG/JPEG, and PNG file-type validation.
-   10 MB maximum file-size validation.
-   SHA-256 duplicate detection.
-   Original document storage in Google Drive.
-   AI text extraction using Google Gemini.
-   AI classification: document type, department, urgency, patient name,
    document date, confidence score, and summary.
-   Confidence-based human-review routing.
-   Human decisions: `approved`, `rejected`, or `needs_correction`.
-   Google Sheets data and event logging.
-   Gmail notifications for reviewers and submitters.

## Workflow

1.  Receive document and submission metadata.
2.  Split uploaded files and validate type and size.
3.  Generate a SHA-256 hash and check for duplicates.
4.  Register new documents in Google Sheets and upload originals to
    Google Drive.
5.  Extract document text with Gemini.
6.  Classify the document and validate the AI response.
7.  Save extracted text and classification results.
8.  Automatically notify the submitter or route low-confidence results
    to human review.
9.  Record the review decision and notify the submitter.

## Technology

-   **Automation:** n8n
-   **AI:** Google Gemini API
-   **Database:** Google Sheets
-   **File storage:** Google Drive
-   **Notifications:** Gmail
-   **Forms:** n8n Form Trigger

## Google Sheets Structure

-   **Documents:** document metadata, extracted text, classification,
    confidence, review decision, and processing status.
-   **Review Logs:** reviewer decisions and notes.
-   **Logs:** duplicate-file and rejected-file events.

## Demonstration Scenarios

All scenarios use synthetic sample files.

  -----------------------------------------------------------------------
  Scenario                            Demonstrated outcome
  ----------------------------------- -----------------------------------
  PDF intake                          Successful extraction and
                                      classification

  PNG intake                          Successful image text extraction
                                      and Radiology classification

  Automatic processing                Classification saved and submitter
                                      notified

  Human review --- approved           Status updated to `approved`

  Human review --- rejected           Status updated to `rejected`

  Human review --- correction         Status updated to
                                      `needs_correction`

  Low-confidence classification       Confidence `0.2`; routed to
                                      `pending_review`

  Duplicate upload                    Duplicate detected and logged; no
                                      second document registration

  Unsupported file                    Rejected and logged

  Oversized file                      20.69 MB file rejected before AI
                                      processing
  -----------------------------------------------------------------------

## Screenshots

The repository includes 17 screenshots:

1.  `01_Workflow_Overview.png`
2.  `02_Document_Intake_Form.png`
3.  `03_Human_Review_Form.png`
4.  `04_PDF_Execution_Success.png`
5.  `05_PDF_Extraction_Result.png`
6.  `06_AI_Classification_Result.png`
7.  `07_PNG_Processing_Result.png`
8.  `08_Approved_Review.png`
9.  `09_Rejected_Review.png`
10. `10_Needs_Correction_Review.png`
11. `11_Duplicate_Detection.png`
12. `12_Unsupported_File_Rejection.png`
13. `13_File_Size_Validation.png`
14. `14_Oversized_File_Rejection.png`
15. `15_Google_Sheets_Database.png`
16. `16_Google_Drive_Storage.png`
17. `17_N8N_Execution_History.png`

## Setup

1.  Prepare an n8n instance.
2.  Create your own Google Gemini API, Google Sheets, Google Drive, and
    Gmail credentials in n8n.
3.  Create a Google Sheets spreadsheet with `Documents`, `Review Logs`,
    and `Logs` worksheets and the expected column headers.
4.  Create a Google Drive folder for uploaded documents.
5.  Import the workflow JSON.
6.  Reconnect your own credentials and select your own spreadsheet and
    Drive folder.
7.  Review the form URLs and integrations in your instance before
    running the demo.

## Security Before Publishing

-   Do not publish API keys, OAuth client secrets, access tokens,
    passwords, or real patient information.
-   The exported workflow contains credential references, not reusable
    secret values; reconnect your own credentials after import.
-   Replace account-specific email addresses, spreadsheet IDs, Drive
    folder IDs, and other personal identifiers before making the
    repository public.
-   Use synthetic data only.

## Limitations

-   AI extraction and classification may be inaccurate; human review is
    provided for low-confidence results.
-   This is an administrative automation demonstration, not a diagnosis
    or treatment system.
-   Execution depends on Google services, Gemini API availability,
    quotas, and permissions.
-   The workflow enforces a 10 MB file-size limit.

## Suggested Repository Structure

``` text
medical-document-intelligence/
├── README.md
├── Medical Document Intelligence.json
└── Screenshots/
    ├── 01_Workflow_Overview.png
    ├── 02_Document_Intake_Form.png
    └── ... (remaining screenshots)
```

## Author

Created as an n8n automation and AI integration portfolio project.
