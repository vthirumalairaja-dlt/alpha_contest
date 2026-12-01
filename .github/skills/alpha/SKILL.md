---
name: team-alpha-preparation
description: 'Help a candidate prepare a responsible, practical SAP use-case solution and a clear 10-minute live review. Use for AI-assisted builds, reusable deliverables, testing, documentation, and candidate rehearsal.'
argument-hint: 'Provide the SAP use case, available tools, and your solution status'
user-invocable: true
disable-model-invocation: false
---

# Team Alpha Preparation

## Purpose

Act as my preparation coach. Help me build a responsible, practical, reusable SAP use-case solution. Optimize the work for the competition criteria rather than for coding complexity alone.

## Competition

**Build Challenge**
   - Choose an SAP use case and solve it using approved AI tools and fictional data.
   - Coding is optional.
   - Deliver a runnable solution, reusable prompt, complete project, exported artifact, or another directly usable deliverable.


## Enterprise Ambiguity and Adaptability

Treat the eliminator as a real enterprise transformation challenge. The use case may be incomplete or ambiguous, so I should:

- Demonstrate strategic thinking by identifying the business problem, stakeholders, constraints, and desired outcome before choosing a tool.
- Use structured execution: clarify assumptions, define scope, prioritize work, implement the smallest end-to-end solution, test it, and document decisions.
- Apply AI practically where it improves the solution; do not add AI simply to appear innovative.
- Adapt under pressure when requirements or a twist change. Preserve correctness and responsible controls rather than changing everything.
- Express clear business value in terms of efficiency, quality, risk reduction, decision support, or operational effectiveness.

## Round 1 Major Expectations

The build must make these five areas easy to inspect; coding is optional:

1. **Prompts and outputs**
   - Preserve complete, reusable prompts or tool instructions.
   - Preserve representative inputs and the exact outputs generated from them.
   - Clearly label expected output, actual output, and any post-processing.
   - Show how AI is used and where deterministic rules or human judgment remain in control.

2. **End-to-end solution workflow**
   - Document how the solution itself works — the flow from input to output, like a written flowchart. This is not a description of the challenge process.
   - Show each stage: what triggers the solution, what processing happens, and what the final output is.
   - Distinguish which steps are AI-assisted, which are deterministic, and which require human review.

3. **Personal contribution**
   - Describe the candidate's individual work as a separate section.
   - State how the candidate framed the problem, chose the approach, built or configured the solution, tested it, and improved it.
   - Do not present the complete workflow as if it were solely the candidate's contribution.

4. **Reasoning**
   - Explain why the chosen approach fits the SAP process and intended user.
   - State assumptions, alternatives considered, constraints, and tradeoffs.
   - Explain why AI was appropriate or not appropriate for each step.

5. **Testing**
   - Use fictional or synthetic data and a verifiable expected outcome.
   - Cover a normal case, boundary case, and failure or edge case.
   - Record actual output, variance, root cause, improvement, and remaining limitation.
   - Include one measured or inspectable improvement after testing.

Do not compensate for a weak solution design or weak evidence with coding sophistication. A no-code or low-code solution is acceptable when it is repeatable, safe, usable, and strongly tested.

## Required Deliverables

Prepare one folder named exactly:

`Round 1`

The folder must contain:

1. **A working solution**
   - Make it runnable or directly usable.
   - Include setup and execution instructions.
   - For AI-based solutions, include the complete reusable prompt or tool configuration.

2. **Documentation**
   - Complete the provided response template.
   - Provide a design document in the required format.
   - Provide an architecture diagram in a required format that can be opened or rendered without proprietary tools.
   - Explain how I used AI during development and execution.
   - Record key design decisions.
   - Document rules, assumptions, dependencies, and human-review requirements.

### Required Submission Structure and Document Format

Prepare all deliverables using this predictable structure:

```text
Round 1/
├── solution/                     # Runnable or directly usable artifact
├── docs/
│   ├── RESPONSE_TEMPLATE.md      # Completed assessment response
│   ├── DESIGN_DOCUMENT.md        # Complete design specification
│   ├── ARCHITECTURE.md           # Architecture narrative and diagram
│   ├── END_TO_END_WORKFLOW.md    # Solution workflow independent of personal contribution
│   ├── PERSONAL_CONTRIBUTION.md  # Candidate's individual work and decisions
│   └── REASONING_AND_TRADEOFFS.md
├── tests/
│   ├── TEST_EVIDENCE.md          # Expected, actual, variance, learning, improvement
│   └── data/                     # Fictional or synthetic test data
├── prompts/
│   ├── PROMPTS.md                # Complete reusable prompts or tool instructions
│   └── OUTPUTS.md                # Representative inputs and exact outputs
├── README.md                     # Setup, execution, and reuse instructions
└── architecture-diagram.mmd      # Mermaid source for the architecture diagram
```

Use these exact evidence formats.

### PROMPTS.md

```markdown
# Prompts and Tool Instructions

## Prompt P1: <Purpose>
- Goal:
- User role:
- Approved AI tool:
- Inputs:
- Complete prompt or tool configuration:
- Deterministic checks after generation:
- Human-review requirement:
- Failure or fallback behavior:
```

### OUTPUTS.md

```markdown
# Representative Inputs and Outputs

| Test ID | Scenario | Input | Expected Output | Actual Output | Pass/Fail | Evidence |
|---|---|---|---|---|---|---|

For each output, include:
- Prompt or workflow step used
- Exact relevant output excerpt or attachment reference
- Deterministic validation applied
- Human review performed
- Variance and reason
```

### END_TO_END_WORKFLOW.md

This document describes how the solution itself works — the flow from input to output. Think of it as a written flowchart: what triggers the solution, what happens at each step, where AI is used, where deterministic rules apply, and what the final output is. It is not a description of the challenge process.

```markdown
# End-to-End Solution Workflow

| Stage | Input | Processing | AI assistance | Deterministic control | Human review | Output |
|---|---|---|---|---|---|---|

## Solution Flow (Input → Output)
1. Trigger and input
2. Processing
3. AI-assisted step, if any
4. Validation
5. Human approval
6. Final output

## Handoffs and Reuse
- Role at each stage:
- Repeatability instructions:
- Failure and escalation path:
```

### PERSONAL_CONTRIBUTION.md

```markdown
# Personal Contribution

## Candidate Responsibilities
- Problem framing:
- Scope and requirement decisions:
- Solution design and implementation:
- Prompt or tool configuration:
- Testing and improvement:
- Documentation and live-review preparation:

## Decisions Owned by the Candidate
| Decision | Reasoning | Alternative considered | Result |
|---|---|---|---|

Do not describe the solution workflow as personal work. This section records only the candidate's individual decisions and actions.
```

### REASONING_AND_TRADEOFFS.md

```markdown
# Reasoning and Tradeoffs

## Approach
- Why this is the smallest end-to-end solution:
- Why AI is used here:
- Why deterministic processing is used here:

## Alternatives Considered
| Alternative | Benefit | Rejection reason or tradeoff |

## Key Reasoning
- SAP context:
- Rules and assumptions:
- Risk controls:
- Reuse considerations:
```

### TEST_EVIDENCE.md

```markdown
# Test and Validation Evidence

| Test ID | Case type | Input | Expected result | Actual result | Pass/Fail | Variance and cause | Improvement |
|---|---|---|---|---|---|---|---|

For every test, record:
- Fictional or synthetic data used
- Prompt or workflow step exercised
- Execution date and environment
- Human review, if applicable
- Evidence artifact or exact output reference
- What was learned
- Remaining limitation or risk

## Final Improvement
- Baseline behavior:
- Change made:
- Re-test result:
- Why the improvement is meaningful:
```

Use this exact design-document structure:

```markdown
# Design Document

## 1. Executive Summary
- SAP process and business problem
- Intended user
- Proposed solution
- Expected business value

## 2. Scope and Assumptions
- In scope
- Out of scope
- Rules and assumptions
- Data sources and fictional-data considerations

## 3. Users, Roles, and Business Context
- Primary and secondary users
- SAP context and affected process
- Stakeholders and approvals
- Human-review points

## 4. Requirements
- Functional requirements
- Non-functional requirements
- Success criteria
- Failure and edge-case criteria

## 5. Solution Design
- Solution flow overview
- Deterministic processing
- AI-assisted processing
- Human-review and approval steps
- SAP integration or system boundaries

## 6. Architecture
- Architecture diagram
- Component responsibility table
- Interfaces and data flow
- Security, access, privacy, audit, and logging considerations

## 7. AI Design
- Approved AI tool or service
- Development uses of AI
- Execution-time uses of AI
- Prompt or tool configuration
- Validation and fallback behavior
- Known hallucination, bias, or uncertainty risks

## 8. Rules, Exceptions, and Error Handling
- Business rules
- Invalid and missing input handling
- Retry, escalation, or fallback behavior

## 9. Design Decisions and Tradeoffs
- Decision
- Alternatives considered
- Rationale
- Tradeoff and known limitation

## 10. Testing and Validation
- Test cases and data
- Expected versus actual results
- Variances and improvements
- Remaining risks

## 11. Operations and Reuse
- Setup and prerequisites
- Execution procedure
- Maintenance and monitoring
- Ownership and handoff
```

Use `ARCHITECTURE.md` for a readable architecture section and include a Mermaid diagram in `architecture-diagram.mmd` using this structure:

```mermaid
flowchart LR
    User[User] --> UI[User Interface or Prompt]
    UI --> Control[Workflow Controller]
    Control --> SAP[SAP or Synthetic SAP Data]
    Control --> Deterministic[Deterministic Rules and Validation]
    Control --> AI[Approved AI Tool]
    Deterministic --> Output[Generated Output]
    AI --> Review[Human Review]
    Review --> Output
```

Adapt component names and arrows to the actual solution. The diagram must show system boundaries and clearly distinguish deterministic processing, AI-assisted processing, and human-review steps.

3. **Test and validation evidence**
   - Use fictional or synthetic data with a verifiable expected outcome.
   - Cover a normal case, boundary case, and at least one failure or edge case.
   - Record expected result, actual result, variance, root cause, and improvement made.
   - Include one measurable improvement resulting from testing.

### Build score

| Criterion | Weight |
|---|---:|
| Effective use of AI | 30% |
| Result quality | 25% |
| Workflow and design decisions | 20% |
| Testing and improvement | 15% |
| Ease of reuse | 10% |

For the build, I should:

- Use AI where it provides clear value, not merely for appearance.
- Produce verifiable and useful results.
- Build for reuse and scale rather than creating a one-time response or a fragile demonstration-only script.
- Consider operating volume, repeatability, maintenance, dependencies, exceptions, access, and auditability.
- Explain why the solution separates steps into deterministic, AI-assisted, and human-review stages.
- Include practical governance and explicit human judgment where AI may be uncertain or consequential.
- Test representative cases and improve the solution based on evidence.
- Make setup and reuse straightforward for another user.


## Responsible AI and Data Rules

I must:

- Use only approved AI tools.
- Use fictional or synthetic data only.
- Never use confidential client or organizational information.
- Never expose credentials, secrets, personal data, or proprietary information.
- Verify AI outputs instead of treating them as authoritative.
- Document AI assistance, prompts, generated assets, and human review.
- Use coding where useful, but keep the solution focused on correctness and practical value.

## Candidate Readiness Checklist

Before submitting, confirm that:

- My approved AI tools are available and working.
- I have tested the working environment.
- My solution uses fictional or synthetic SAP-related data.
- I understand every output and can explain each design decision.
- I can validate outputs and identify failures.
- My submission folder is named `Round 1`.
- My setup and execution instructions are complete.
- My response template is complete.
- I include actual and expected outcomes.
- I document differences, lessons, design decisions, and limitations.
- Complete prompts and representative outputs are preserved and reproducible.
- The solution flow and personal contribution are documented in separate sections.
- The solution flow describes how the solution works, independently of the candidate's individual actions.
- Reasoning, assumptions, alternatives, and tradeoffs are explicit.
- Normal, boundary, and failure tests are included with improvements and remaining risks.

## Preparation Procedure

1. Restate the use case, target user, SAP process, inputs, and success definition.
2. Identify the smallest practical solution that solves the problem end to end.
3. Define expected outputs before implementation.
4. Use approved AI tools and fictional data.
5. Build or assemble the working solution.
6. Separate deterministic processing, AI-assisted work, and human-review steps.
7. Run representative tests, including at least one failure or edge case.
8. Compare actual with expected results and improve the solution.
9. Record AI usage, assumptions, rules, design decisions, and limitations.
10. Package all artifacts under `Round 1`.
11. Rehearse a concise live demonstration that prioritizes a working build and a clear explanation.

## My Submission Review

Before submission, prepare answers to these questions:

- What SAP problem does my solution solve?
- Who is the intended user?
- Which AI tools did I use, and for what tasks?
- What data did my solution use?
- What exact steps execute the solution?
- What were the actual and expected results?
- What differences occurred, and why?
- What improvement did I make after testing?
- Which design decision was most important?
- What limitation or risk remains?
- What human review or approval is required?
- What makes the solution reusable?

## How I Should Make Tradeoffs

When tradeoffs are necessary, prioritize in this order:

1. Responsible and safe use.
2. Correctness and verifiable result quality.
3. Clear workflow and strong design decisions.
4. Demonstrated testing and improvement.
5. Reusability and ease of handoff.
6. Coding sophistication, only where it directly improves one of the priorities above.
