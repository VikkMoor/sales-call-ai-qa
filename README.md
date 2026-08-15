# Sales Call AI Quality Analyzer

AI-powered workflow for transcribing and analyzing sales calls using Make, OpenAI Whisper, GPT-4o-mini, and Google Sheets.

## Overview

This project automates the quality analysis of sales calls.

The workflow receives an audio recording by email, transcribes the conversation, analyzes the manager's performance using an LLM, and saves structured results to Google Sheets.

The system evaluates the conversation from both a sales and quality-control perspective.

## Workflow

Gmail → Whisper → GPT-4o-mini → Google Sheets

![Make workflow](examples/make_workflow.png)

### Main stages

1. **Gmail**
   - Receives an email with an audio recording.
   - Extracts the attached audio file.

2. **OpenAI Whisper**
   - Converts the audio recording into text.
   - Produces the call transcript for further analysis.

3. **OpenAI GPT-4o-mini**
   - Identifies the client's main need.
   - Detects actual objections and doubts.
   - Evaluates the manager's performance.
   - Generates structured recommendations based on the analysis.

4. **Google Sheets**
   - Stores the structured analysis results.
   - Provides a convenient format for reviewing multiple calls.

## Analysis Metrics

The system evaluates:

- Overall manager performance
- Conversation structure
- Need identification
- Objection handling
- Call closing
- Manager strengths
- Manager weaknesses
- Recommendations for improvement

## Structured Output

The AI generates structured JSON instead of an unstructured text response.

Example:

```json
{
  "client_need": "Information about order delivery and payment options",
  "objections": [],
  "manager_score": 8,
  "structure_score": 7,
  "need_identification_score": 7,
  "objection_handling_score": 8,
  "closing_score": 8,
  "strengths": [
    "Good knowledge of the product and company processes",
    "Provided information about available options"
  ],
  "weaknesses": [
    "Some explanations could be more structured"
  ],
  "recommendations": [
    "Structure answers more clearly",
    "Provide concise explanations of payment and delivery options"
  ]
}
```
### Data Mapping

The structured AI output is mapped to individual Google Sheets columns, allowing the results of multiple calls to be stored and reviewed in a consistent format.

![Google Sheets field mapping - part 1](examples/google_sheets_mapping_01.png)
![Google Sheets field mapping - part 2](examples/google_sheets_mapping_02.png)

The structured analysis is then stored in Google Sheets for further review.

![Google Sheets output](examples/google_sheets_results.png)

## Prompt Engineering

The system prompt was iteratively improved based on test call results.

The main goal was to distinguish genuine customer objections from ordinary questions about:

- price;
- availability;
- delivery;
- payment;
- production time;
- order processing.

For example, a customer asking about delivery time is not automatically considered an objection.

If no explicit objection is present, the model returns:

```json
"objections": []
```

The prompt was also optimized to reduce unnecessary token usage while preserving the quality of analysis.

## Technologies

- Make
- OpenAI Whisper
- OpenAI GPT-4o-mini
- Gmail
- Google Sheets
- JSON
- Prompt Engineering

## Make Blueprint

An anonymized Make Blueprint is included in the `blueprint/` directory.

The Blueprint contains the workflow structure and module configuration used during development. Connection-specific data and other environment-dependent information were removed before publication.

The Blueprint can be imported into Make and configured with your own connections.

### Importing the Blueprint

1. Open Make and create a new scenario.
2. Import `sales_call_quality_analyzer.blueprint.json`.
3. Configure your own Gmail, OpenAI, and Google Sheets connections.
4. Review the module settings and field mappings.
5. Test the scenario with a sample audio recording.  
  
## Data Privacy

Audio recordings used during development and testing are not included in this repository.

The published Make Blueprint has been anonymized before publication. Connection identifiers and environment-specific information were removed.

The repository contains only demonstration materials.

## Project Purpose

The project demonstrates how AI and workflow automation can be used to support a sales quality-control process.

The workflow can help sales teams identify recurring customer concerns, evaluate manager performance, and generate actionable recommendations for improving sales conversations.
