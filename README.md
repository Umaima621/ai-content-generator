# AI Content Generator

An n8n workflow that turns a short form into a ready-to-edit draft
in Google Docs.

## Problem
Writing first drafts and copying them into documents takes time.

## How it works
1. The user submits a form
2. An AI Agent with Google Gemini writes the content
3. A Google Doc is created, titled with the topic
4. The content is inserted into the document

## Inputs
Topic, target audience, content type, tone and key points

## Tools
n8n, Google Gemini, Google Docs

## Setup
1. Import `ai-content-generator.json` into n8n
2. Add your Gemini and Google Docs credentials
3. Select a Drive folder in "Create a document"
4. Submit a test form

## Screenshot
![Workflow](workflow.png)

## Limitations
- Content needs human review and fact-checking
- No input validation or error handling yet