# Automated Text-to-Speech File Generator & Uploader

## Project Description:
Built an automation workflow in n8n that converts text into speech using the ElevenLabs Text-to-Speech API and automatically uploads the generated audio file to Google Drive. The workflow runs on a schedule trigger, processes text dynamically, generates an MP3 file, saves it locally, and then uploads it to cloud storage — fully automated with no manual steps.

## Workflow Overview:

- **Schedule Trigger** – Initiates the workflow automatically at specific intervals (e.g., daily or hourly).

- **ElevenLabs API Node** – Sends text data to the ElevenLabs API to generate natural-sounding voice output (Text-to-Speech).

- **Write Binary File Node** – Converts and saves the generated audio (binary data) as an MP3 file on the system.

- **Google Drive Node** – Uploads the generated audio file to a predefined folder on Google Drive for storage or sharing.

## Tools & Technologies Used:

- **n8n** – No-code/low-code automation platform to build the workflow.

- **ElevenLabs API** – AI Text-to-Speech generation API.

- **Google Drive API** – For automatic file uploads and storage management.

- **HTTP Request Node** – To handle custom API calls and authentication.

## Key Highlights:

- End-to-end AI + Automation integration using APIs.

- Created a hands-free content generation system (audio creation + cloud upload).

- Demonstrates API integration, workflow design, and process automation skills.

- Ideal for content creators, podcasters, or news automation systems.

- Binary File Handling – For audio file creation and processing.

- Automation Concepts – Triggers, workflow orchestration, and integration pipelines.

## Workflow Screenshot
<img width="1121" height="308" alt="image" src="https://github.com/user-attachments/assets/d501f6e0-62c7-4a86-a88f-e0c3283efc29" />
