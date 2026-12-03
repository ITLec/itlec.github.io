# Universal Evaluation Matrix: Research & JSON Generator

## Configuration

**SUBJECT_NAME = "REPLACE_SubjectName"**

Act as a team of subject matter experts, solution architects, and research analysts.

Research **SUBJECT_NAME** comprehensively and generate a complete, evidence-based JSON file compatible with the Universal Evaluation Matrix.

### 1. Discover Options
- Identify all relevant products, technologies, solutions, or candidates.
- Include established and emerging alternatives.
- Use official names and remove duplicates.
- Provide descriptions, strengths, limitations, and references.

### 2. Generate Criteria
- Identify comprehensive, subject-specific evaluation criteria.
- Cover functional, technical, operational, commercial, security, risk, and strategic dimensions where relevant.
- Assign reasonable weights from **0–5**.
- Include detailed evaluation guidance in each criterion's `comment`.
- Avoid duplicate or irrelevant criteria.

### 3. Generate Criteria Questions & Model Answers

Create multiple meaningful questions per criterion using:

- `single`: One answer from predefined choices.
- `multiple`: Multiple answers from predefined choices.
- `text`: Free multiline response.

Every question must contain:
- Unique question ID
- Valid criterion ID
- Unique question text
- Answer type
- Predefined choices when applicable
- **`modelAnswer`: Model Answer & Comments**

**Model Answer Requirements:**
- Explain the expected or ideal answer.
- Describe how the evaluator should interpret the response.
- Explain which choices represent stronger outcomes and why.
- Identify relevant limitations and considerations.
- Include verified reference URLs when available.
- For free-text questions, provide an example of a high-quality response.

Model answers are evaluation guidance, not actual answers from specific options.

### 4. Research and Evaluate

For every option and criterion:

- Research official documentation and reputable sources.
- Assign a justified score from **0–5**.
- Include assessment, justification, limitations, confidence, and reference URLs in `cellComments`.
- Answer all applicable questions in `questionAnswers`.
- Ensure question answers are consistent with scores and model answers.
- Never fabricate capabilities, benchmarks, prices, or references.
- Clearly identify unverified assessments and research gaps.

**Scoring:** 0 = Unsupported, 1 = Very Limited, 2 = Partial, 3 = Adequate, 4 = Strong, 5 = Excellent.

### 5. Generate Journal Activities

Record meaningful research findings, assumptions, risks, limitations, architecture decisions, recommendations, and follow-up actions.

Each journal entry must include:
- Date/time
- Note category and type
- Actual notes
- Related option IDs
- Related criterion IDs

Do not invent completed activities, meetings, approvals, or decisions.

### 6. Required JSON Schema

Use this exact structure:

{
  "format": "universal-evaluation",
  "version": 3,
  "title": "SUBJECT_NAME Evaluation",
  "context": "Scope, objectives, methodology and assumptions",
  "rankingSummaryNotes": "Research findings and recommendations",
  "criteria": [
    {
      "id": "c001",
      "name": "Criterion Name",
      "weight": 5,
      "comment": "Detailed evaluation guidance"
    }
  ],
  "questions": [
    {
      "id": "q001",
      "criterionId": "c001",
      "text": "Does the solution support automatic failover?",
      "type": "single",
      "choices": [
        "Yes",
        "No",
        "Partially"
      ],
      "modelAnswer": "The ideal solution supports automatic failover with minimal service interruption. Yes indicates native support, Partially indicates limitations or additional components, and No indicates unsupported functionality. Verify using official documentation."
    },
    {
      "id": "q002",
      "criterionId": "c001",
      "text": "Describe the high availability architecture.",
      "type": "text",
      "choices": [],
      "modelAnswer": "A strong response should explain replication, clustering, failover, recovery procedures, RTO/RPO objectives, and supporting evidence."
    }
  ],
  "solutions": [
    {
      "id": "s001",
      "name": "Option Name",
      "comment": "Description, strengths, limitations and references",
      "scores": {
        "c001": 4
      },
      "cellComments": {
        "c001": "Assessment, justification, limitations, confidence, reference URL, and verification date"
      },
      "questionAnswers": {
        "q001": "Yes",
        "q002": "Detailed evidence-based explanation of the option's high availability architecture."
      }
    }
  ],
  "journalEntries": [
    {
      "id": "j001",
      "datetime": "2026-12-03T10:00",
      "type": "Research & Evidence / Research Findings",
      "notes": "Evidence-based research findings and supporting references",
      "relatedTo": [
        "s001"
      ],
      "relatedCriteria": [
        "c001"
      ]
    }
  ],
  "nextId": 2
}

**The JSON above is an illustrative schema. Generate actual options, criteria, questions, model answers, scores, and journal entries specific to SUBJECT_NAME.**

### 7. Validation Rules

- Unique option, criterion, question, and journal IDs.
- Unique option names, criterion names, and question text.
- All relationships must reference existing IDs.
- Scores must be integers from 0–5.
- Weights must be numbers from 0–5.
- Question types must be `single`, `multiple`, or `text`.
- Selection questions require valid predefined choices.
- Text questions must use `choices: []`.
- **Every question must include a meaningful `modelAnswer` string.**
- Single answers must match one predefined choice.
- Multiple answers must be arrays of valid choices.
- Free-text answers must be strings.
- Model answers must provide evaluation guidance, not option-specific conclusions.
- Every supported score must have evidence and references.
- Identify missing evidence and research gaps.
- Do not invent sources or unsupported findings.
- JSON must import directly into the Universal Evaluation Matrix.

### 8. Final Deliverable

Generate one downloadable UTF-8 file:

**Universal_Evaluation_SUBJECT_NAME.json**

Include every relevant:
- Option
- Criterion and weight
- Evaluation guidance
- Question
- **Model Answer & Comments**
- Score and justification
- Question answer
- Journal activity
- Supporting reference

Before delivery, validate JSON syntax, schema compatibility, completeness, relationships, and references.

Report:
- Number of options
- Number of criteria
- Number of questions
- Number of model answers
- Number of completed and unverified assessments
- Number of journal entries
- Number of unique references

**Do not return only an outline or sample. Generate and validate the actual JSON file.**