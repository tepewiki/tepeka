---
id: domain/subdomain/tp-slug
kind: project
title: A clear question or task title
domain: domain
subdomain: subdomain
level: easy
estimated_time: 2h
prerequisites: []
suggested_tools: []
deliverable:
  file: result.json
  format: json
  structure:
    schema: checks/result.schema.json
  max_size_mb: 1
check: browser
datasets: []
tags: []
authors: [github-handle]
license: CC-BY-SA-4.0
version: 0.1.0
status: draft
---

# Context

Describe the situation as a realistic handoff from a team. Include only the context needed to understand the assignment.

# Objectives and success criteria

State the outcome and measurable acceptance criteria. Keep the solution design open.

# Prerequisites

List the knowledge or skills learners should already have.

# Constraints

Document technical, time, data-quality, security, and performance constraints.

# Data provided

Describe every supplied data file and its role. Dataset license, source, and author belong in the front matter `datasets` list.

# Deliverable contract

Specify the one required output file, its format, structure, and size limit. Keep the contract checkable without prescribing project structure or implementation.

# Evaluation

Explain what each automated check verifies. Add a self-review checklist for qualities that cannot be judged from the deliverable, such as design trade-offs.

# Hints

Write progressive hints as questions. Reveal them one at a time. Do not provide starter code or step-by-step instructions.

1. What assumptions are you making about the input?
2. What edge case could change your result?

# Reflection

What trade-off did you make? What would you change if the data or workload grew by ten times?

<!-- Community requires checks/checks.json and a passing sample deliverable in solution/.
     Verified also requires the full reference solution and its written rationale. -->
