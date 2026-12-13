# AI Daily Study Plan Automation (Make.com + Google Docs + OpenAI + Gmail)

An automated AI workflow built in **Make.com** that monitors a Google Drive folder for new Google Docs, generates a beginner-friendly daily study and preparation guide using **OpenAI**, emails the study guide via **Gmail**, and automatically writes the generated content directly back into the Google Doc.

## Workflow Overview

1. **Trigger — Google Docs (`Watch Documents`):** Monitors the `make test docs` folder in Google Drive whenever a new document is created.
2. **AI Engine — OpenAI (`Simple text prompt`):** Reads the document title (`Name`) and generates a structured, easy-to-follow 4-bullet study and preparation plan.
3. **Email Delivery — Gmail (`Send an email`):** Sends the AI-generated study guide directly to the user's inbox with the document title in the subject line.
4. **Document Writer — Google Docs (`Insert a Paragraph to a Document`):** Appends the AI-generated study plan directly into the body of the newly created Google Doc.
5. <img width="1742" height="652" alt="Screenshot 2026-12-13 140652" src="https://github.com/user-attachments/assets/68cf2873-bc5f-4b81-93d4-938367574c01" />


## Tools & Integrations
- **Make.com** (Scenario orchestration & dynamic data mapping)
- **Google Docs & Google Drive** (Document trigger & automated paragraph insertion)
- **OpenAI API** (Prompt engineering & study guide generation)
- **Gmail** (Automated email delivery)

## Repository Contents
- `blueprint.json` — Complete Make.com scenario blueprint ready to import.
- `workflow.png` — Visual overview of the completed 4-module automation.
