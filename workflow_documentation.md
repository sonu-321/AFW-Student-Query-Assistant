# AFW Student Query Assistant – Workflow Documentation

## 1. Workflow Purpose
The workflow is designed to automate the initial handling of student queries related to the AI & the Future of Work course.

## 2. Workflow Components

### Gmail Trigger
Identifies incoming emails related to AFW or Future of Work.

### Gemini Query Classification
Understands the student's email and identifies the type of query.

### NotebookLM Knowledge Retrieval
Checks the query using approved course documents:
- AFW Course Briefing
- FIIB Student Handbook – PGDM
- FIIB Student Handbook – PGDMFM

### Decision Step
Evaluates whether the query can be handled safely using the available policy information.

### Google Sheets Review Queue
Records cases that require further attention or human intervention.

### Email Reply
Provides a response based on the student email and NotebookLM output.

## 3. Workflow Sequence

Student Email → Gmail Trigger → Gemini → NotebookLM → Decision → Review Queue (if required) → Email Reply

## 4. Human Oversight
Queries involving personal student records, academic exceptions, or decisions requiring faculty authority should not be automatically approved.

## 5. Limitations
The workflow is a classroom simulation. It does not connect to official student databases or independently verify student attendance records.

## 6. Learning
This workflow demonstrates how AI tools can be integrated into a structured process to support operational efficiency, consistent communication, and responsible decision-making.
