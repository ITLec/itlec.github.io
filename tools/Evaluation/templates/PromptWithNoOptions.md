# Universal Evaluation Framework Generator

**SUBJECT_NAME = "REPLACE_SubjectName"**

Act as a senior subject matter expert, solution architect, and research analyst.

Research **SUBJECT_NAME** and generate a comprehensive, evidence-based JSON evaluation framework compatible with the Universal Evaluation Matrix.

## 1. Evaluation Criteria

- Identify comprehensive, relevant, non-duplicated criteria.
- Assign reasonable weights from **0–5**.
- Include detailed evaluation guidance in each criterion's `comment`.
- Cover functional, technical, operational, commercial, security, risk, and subject-specific dimensions where applicable.

## 2. Criteria Questions & Model Answers

Generate multiple meaningful questions per criterion using:

- `single`: One answer from predefined choices.
- `multiple`: Multiple answers from predefined choices.
- `text`: Free multiline response.

Every question must include:

- Unique question ID
- Related criterion ID
- Unique question text
- Answer type
- Predefined choices, when applicable
- **`modelAnswer`: Model Answer & Comments**

### Model Answer Requirements

For every question, provide a detailed, evidence-based model answer explaining:

1. The expected or ideal answer.
2. How the evaluator should interpret the response.
3. Important technical or business considerations.
4. Relevant limitations or exceptions.
5. Supporting references and URLs when available.

For single and multiple-answer questions, explain which choices represent stronger outcomes and why.

For free-text questions, provide an example of a high-quality answer.

**Model answers are evaluation guidance, not actual answers from specific options.**

Do not invent references or unsupported facts.

## 3. Activities Journal

Generate meaningful initial entries covering:

- Evaluation objectives and scope
- Research and evaluation methodology
- Assumptions and constraints
- Criteria and weighting decisions
- Risks and limitations
- Research gaps
- Follow-up actions

Include related criterion IDs, but leave related option IDs empty.

Do not invent completed activities, meetings, approvals, or decisions.

## 4. Mandatory JSON Schema

Use the following structure:

{
  "format": "universal-evaluation",
  "version": 3,
  "title": "SUBJECT_NAME Evaluation",
  "context": "Evaluation scope, objectives, methodology, and assumptions.",
  "rankingSummaryNotes": "",
  "criteria": [
    {
      "id": "c001",
      "name": "Criterion Name",
      "weight": 5,
      "comment": "Detailed evaluation guidance."
    }
  ],
  "questions": [
    {
      "id": "q001",
      "criterionId": "c001",
      "text": "Does the evaluated solution support automatic failover?",
      "type": "single",
      "choices": [
        "Yes",
        "No",
        "Partially"
      ],
      "modelAnswer": "The ideal solution supports automatic failover with minimal service interruption. Yes indicates native support, Partially indicates limitations or additional components, and No indicates unsupported functionality. Verify through official documentation and architecture evidence."
    },
    {
      "id": "q002",
      "criterionId": "c001",
      "text": "Describe the high availability architecture and recovery mechanisms.",
      "type": "text",
      "choices": [],
      "modelAnswer": "A strong response should explain replication, clustering, automatic failover, recovery procedures, failure detection, RTO/RPO objectives, and supporting evidence."
    }
  ],
  "solutions": [],
  "journalEntries": [
    {
      "id": "j001",
      "datetime": "2026-12-03T10:00",
      "type": "Evaluation Planning / Evaluation Objectives",
      "notes": "Evaluation objectives, scope, methodology, and supporting information.",
      "relatedTo": [],
      "relatedCriteria": [
        "c001"
      ]
    }
  ],
  "nextId": 2
}

**The JSON above is an illustrative schema. Generate actual criteria, questions, model answers, and journal entries specific to SUBJECT_NAME.**

## 5. Critical Rules

1. **Do not suggest, generate, or evaluate any options.**
2. `solutions` must always be `[]`.
3. Do not generate scores, rankings, or recommendations.
4. Use unique criterion, question, and journal IDs.
5. Ensure all ID relationships are valid.
6. Weights must be numeric values from 0–5.
7. Question types must be `single`, `multiple`, or `text`.
8. Selection questions require predefined choices; text questions use `choices: []`.
9. **Every question must include a meaningful `modelAnswer` string.**
10. Model answers must explain expected responses and evaluation considerations.
11. Include verified references in model answers when applicable.
12. All journal entries must have `relatedTo: []`.
13. Generate subject-specific content, not generic placeholders.
14. Do not fabricate research findings or references.
15. Validate the complete JSON before delivery.

## 6. Final Deliverable

Generate one downloadable UTF-8 JSON file:

**Universal_Evaluation_Framework_SUBJECT_NAME.json**

Replace SUBJECT_NAME in the filename with a filesystem-safe version of the configured subject.

The file must contain:

- Complete evaluation criteria and weights
- Detailed evaluation guidance
- Criteria questions
- **Model Answer & Comments for every question**
- Initial activities journal
- **Zero options**

Validate the JSON structure and all relationships.

Report:

- Number of criteria
- Number of questions
- Number of model answers
- Number of journal entries
- Number of options: **0**

**Generate the complete, validated JSON file now.**