# AI-Invoice Processing Automation

An end-to-end invoice processing automation built with Microsoft Power Platform.

The solution 
    - automatically processes PDF invoices uploaded to **OneDrive**,
    - extracts invoice data using **AI Builder**,
    - validates the extracted information,
    - detects duplicate invoices,
    - routes high-value invoices for human approval,
    - stores the results in Dataverse,
    - provides operational monitoring through a Power BI dashboard.

## Project Goal

The goal of the projet was to automate an invoicing process worklfow while handling cases where human intervention is needed.

## Technologies

  - Microsoft Power Automate
  - Microsoft AI Builder
  - Microsoft Datavere
  - Microsoft Power BI

## Workflow

  1. A PDF invoice is uploaded to a OneDrive folder
  2. Power Automate automatically triggers the workflow<img width="1068" height="477" alt="arcihecture" src="https://github.com/user-attachments/assets/97c12de2-599d-4905-8f84-edbee1049b50" />

  3. AI Builder extractrs invoice information from the document
  4. Dataverse is queried to check whether the invoice number already exists
  5. Duplicate invoices are marked as "Duplicate"
  6. The AI confidence score of the supplier/vendor name is validated
       - low confidence invoices are marked as "Needs review"
       - invoices above the approval threshold are routed for human approval
  7. Approved invoices are marked as "Processed"
  8. Rejected invoices are marked as "Rejected"
  9. Valid invoices below the approval threshold are processed automatically
  10. Processing failures are captured and marked as "Error"
  11. Power BI visualies invoice processing results and automation performance

## Future Improvements

 - **Supplier master data validation** – validate extracted supplier information against an approved supplier database before processing
 - **Advanced confidence scoring** – calculate an overall invoice confidence score using multiple extracted fields instead of relying only on the supplier name confidence
 - **Automated notifications** – notify reviewers when an invoice requires manual review, approval, or encounters a processing error
 - **Manual review application** – create a Power Apps interface where users can review, correct, and resubmit invoices marked as "Needs Review"
 - **Automatic document archiving** – move successfully processed invoices to an archive folder and separate rejected or problematic documents

## Screenshots

  ### Architecture
  <img width="1068" height="477" alt="arcihecture" src="https://github.com/user-attachments/assets/4d1e2942-bec8-4087-8d17-c8a3b6c912b2" />

  ### Power Automate Workflow
  <img width="868" height="1119" alt="pwa_overview" src="https://github.com/user-attachments/assets/91d74559-8dfa-4cd2-9bb5-2f78c9a527cf" />

  ### Dataverse Records
  <img width="1979" height="329" alt="dataverse" src="https://github.com/user-attachments/assets/0b7a63e4-45e9-4e0e-bec4-2b1b0905e647" />

  ### Power BI Dashboard
  <img width="1671" height="944" alt="dashboard" src="https://github.com/user-attachments/assets/744716e4-b5eb-4536-bc07-7bad1adb1e6f" />
