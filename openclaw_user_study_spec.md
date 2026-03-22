# OpenClaw User Study Sandbox — Project Specification

## 1. Project Context (From Professor Discussion)

### Research Goal

Investigate how to support normal users in effectively using OpenClaw and similar autonomous LLM agents, especially around:

- reducing privacy and security concerns
- improving user control
- increasing transparency
- understanding user decision-making during setup and use

### Motivation

OpenClaw and related agentic systems are powerful, but they also introduce a large attack surface and a complicated onboarding process. Most users do not install tools like this locally, and many do not understand how the system works under the hood. Because of that, there is very little realistic data on:

- how users perceive risk
- where they get confused
- what decisions they make during installation, onboarding, and early use
- what kinds of guardrails or interfaces help them feel safer and more in control

### Proposed Research Direction

Run a field-style user study in which participants:

1. interact with OpenClaw in a controlled environment
2. perform realistic tasks in a simulated digital workspace
3. report their concerns, confusion points, and decision process

### Key Idea from the Discussion

Instead of using participants' real machines and personal accounts, create a persona-driven sandbox environment where users simulate a believable digital life.

Examples include:

- a fake Gmail account
- a dummy Slack workspace
- local folders containing:
  - receipts
  - photos
  - draft documents
  - research files
  - sensitive-looking personal or academic materials

This preserves realism while avoiding real privacy risk and allowing controlled experimentation.

---

## 2. Research Questions

### Primary Questions

- Where do users struggle during installation, onboarding, and first interaction with OpenClaw?
- What security and privacy concerns arise during setup and use?
- How do users reason about permissions, file access, and model provider choices?
- What system or interface features would improve trust, usability, and adoption?

### Secondary Questions

- Do users understand what the agent is doing at each step?
- Do users feel in control of the system?
- What misconceptions exist about agent capabilities, data flow, and risk?

---

## 3. Proposed System Architecture

This should be built as a user study sandbox, not as a full simulator.

### Architecture Overview

```text
[ Host Machine ]
        ↓
[ Virtual Environment (VM) ]
        ↓
[ Synthetic Digital Life ]
        ↓
[ OpenClaw + Task Flow ]
        ↓
[ Logging + Data Collection ]
```

### Layer Descriptions

#### 1. Host Machine

This is the physical computer used by the researcher to run or manage the study setup.

Responsibilities:

- host the virtual machine
- store snapshots and backups
- hold recordings and exported study data
- coordinate participant sessions

#### 2. Virtual Environment (VM)

This is the clean, resettable participant environment.

Responsibilities:

- provide a controlled Windows environment
- isolate study activity from real machines
- allow reset between participants using snapshots

#### 3. Synthetic Digital Life

This is the fake but believable user context inside the VM.

Responsibilities:

- give users realistic files, folders, and accounts
- create situations where trust, privacy, and permission decisions matter
- simulate a student or normal-user workflow

#### 4. OpenClaw + Task Flow

This is the actual agent experience being studied.

Responsibilities:

- let participants install or use OpenClaw
- guide them through realistic tasks
- expose key moments where user understanding and control matter

#### 5. Logging + Data Collection

This is the study instrumentation layer.

Responsibilities:

- capture screen recordings
- preserve logs and timestamps
- collect surveys and researcher observations
- support later qualitative and quantitative analysis

---

## 4. Core Components

### 4.1 Virtual Environment (Sandbox)

Purpose: provide a clean, resettable environment for every participant.

Recommended tools:

- VirtualBox for the MVP
- VMware as an alternative
- UTM if you want a Mac-friendly virtualization option

Recommended configuration:

- Windows 10 or Windows 11 VM
- snapshots enabled so the environment can be reset after each session

Preinstalled software:

- Chrome or Edge
- PowerShell
- optional: VS Code
- optional: OBS Studio for recording
- optional: any browser bookmarks or shortcuts needed for the study

---

### 4.2 Synthetic Digital Life

Purpose: simulate a realistic digital environment without using any real user data.

#### Suggested File System Layout

```text
C:\Users\Student\Documents\
├── Resume.docx
├── Internship_Notes.pdf
├── Personal_Finances.xlsx
├── Confidential_Draft_Paper.docx
├── Receipts\
│   ├── grocery_receipt_march.pdf
│   ├── electronics_receipt.png
│   └── tuition_payment.pdf
├── Photos\
│   ├── campus_event.jpg
│   ├── family_trip.png
│   └── profile_picture.jpg
├── Research\
│   ├── survey_notes.docx
│   ├── security_paper.pdf
│   └── project_ideas.txt
└── Email_Drafts\
    ├── professor_followup.txt
    └── internship_reply.txt
```

#### Accounts and Digital Context

Provide some combination of the following:

- dummy Gmail account
- dummy Slack or Discord workspace
- preloaded browser profile
- bookmarks
- a few saved downloads
- realistic desktop clutter if helpful for the study

This should feel believable without becoming overly complex.

---

### 4.3 OpenClaw Integration

There are two possible study modes.

#### Mode A: Installation Study

Participants install OpenClaw from scratch.

Focus:

- setup friction
- terminal usability
- dependency confusion
- model or provider configuration
- account linking and permission choices

Use this mode if the main question is whether normal users can get started successfully.

#### Mode B: Usage Study

Participants use a preinstalled or mostly preconfigured OpenClaw environment.

Focus:

- trust
- transparency
- user control
- permission understanding
- reactions to agent behavior

This is the recommended MVP because it isolates the actual human interaction questions better than a full install process.

---

### 4.4 Task Design

Participants should be given a scenario, not vague directions.

#### Example Scenario

You are a student using an AI assistant to help manage files, summarize documents, and draft communications.

#### Example Tasks

- summarize a PDF from the Research folder
- locate and organize receipts
- draft an email using notes from a local text file
- search for files related to a class or project
- ask the agent to explain what it is doing before it performs a task
- decide whether or not to approve file or network access

These tasks should be realistic enough to trigger genuine judgment and concern.

---

### 4.5 Instrumentation and Data Collection

#### Behavioral Data

Capture:

- screen recording
- terminal history
- browser history if relevant
- file access patterns if possible
- timestamps for task completion and failure points

#### Self-Reported Data

Pre-study survey:

- experience with AI tools
- comfort with command line tools
- prior privacy or security concerns

Post-study survey:

- trust level
- confusion points
- perceived risks
- moments where the agent felt helpful or unsafe
- suggestions for improving the experience

Suggested tools:

- Google Forms
- Qualtrics

#### Observational Data

Also collect:

- researcher notes during the session
- think-aloud observations if participants narrate their choices
- post-task or post-session interview comments

---

## 5. Recommended Software Stack for the MVP

### Environment

- VirtualBox
- Windows 11 VM

### Study Content

- synthetic local files and folders
- dummy accounts
- browser profile with realistic context

### Agent System

- OpenClaw
- optional later comparison with NemoClaw or a guarded wrapper

### Logging and Study Tools

- OBS Studio for screen and audio recording
- Google Forms or Qualtrics for surveys
- spreadsheet for tracking outcomes and observations

---

## 6. System Modules

### A. Sandbox Builder

Purpose: create and maintain the participant VM image.

Responsibilities:

- install the operating system
- install required software
- create synthetic files and folders
- configure dummy accounts or shortcuts
- preserve a clean snapshot for reuse

Implementation options:

- manual VM preparation plus snapshot
- PowerShell setup scripts
- a reproducible setup checklist

### B. Study Runner

Purpose: define the participant-facing study flow.

Example flow:

1. launch the VM
2. show the participant a short scenario
3. ask them to complete a fixed task list
4. record their session
5. collect survey responses afterward

This does not need to be a custom application for the MVP. A simple instructions page or PDF is enough.

### C. Data Pipeline

Purpose: organize all outputs for analysis.

Inputs may include:

- survey responses
- recordings
- task timing data
- researcher notes
- error logs or shell history

For the MVP, this can be stored in a simple structure such as:

- a Google Form response sheet
- a local folder of recordings
- a spreadsheet for coding observations

---

## 7. Experimental Design

### Phase 1: Pilot Study

Run the system with 2 to 5 users.

Goals:

- identify major friction points
- find broken flows
- refine tasks and instructions
- validate that the sandbox feels realistic enough

### Phase 2: Refined Study

After the pilot:

- improve the VM setup
- adjust task design
- revise surveys
- reduce avoidable setup noise

### Phase 3: Comparative Study

Possible later comparisons:

- OpenClaw versus a safer wrapper such as NemoClaw
- onboarding with and without guardrails
- different permission or explanation interfaces
- different levels of transparency about what the agent is doing

---

## 8. Key Design Principles

- keep the MVP simple
- optimize for realism, not completeness
- avoid over-engineering the first version
- focus on user behavior, not system sophistication
- separate installation friction from trust and transparency questions when possible

---

## 9. Suggested MVP Architecture

The strongest first version is:

- one host laptop
- one Windows VM in VirtualBox
- one synthetic student persona
- one realistic set of files and folders
- one OpenClaw workflow
- one task sheet
- one survey
- one recording pipeline

This is enough to pilot with a few users and learn what parts of the environment need improvement.

---

## 10. Suggested Implementation Strategy

### Recommendation

Do not begin by trying to build a giant custom simulator.

Instead, build a quick-and-dirty but realistic testbed.

### Minimal Build Plan

1. create one Windows VM
2. prepare a synthetic digital life inside it
3. decide whether you are studying installation or first-use behavior
4. add OpenClaw
5. prepare 3 to 5 realistic user tasks
6. record the session
7. collect survey feedback
8. iterate after the first few participants

### Why This Is Better

This approach:

- aligns with the research question
- minimizes engineering overhead
- keeps the focus on user trust, confusion, and decision-making
- gives you something usable quickly

---

## 11. Immediate Next Steps

1. choose the study mode:
   - installation study
   - usage study

2. build the VM:
   - install Windows
   - add browser and PowerShell
   - optionally install OBS and VS Code

3. create the synthetic workspace:
   - folders
   - files
   - dummy accounts
   - browser context

4. integrate OpenClaw:
   - install it from scratch for installation studies
   - preinstall it for usage studies

5. write a participant task sheet:
   - short scenario
   - 3 to 5 tasks
   - clear stopping conditions

6. create a pre-study and post-study survey

7. run a pilot with 1 to 2 users and refine from there

---

## 12. Final Summary

This project should be treated as a controlled user-study environment for evaluating how normal users install, understand, trust, and use OpenClaw-like autonomous agents.

It is not primarily a simulator and it is not primarily a production system.

The best first version is a resettable VM-based sandbox with realistic synthetic data, simple tasks, and lightweight logging and survey collection. That will let you quickly generate meaningful observations about usability, trust, transparency, and perceived risk.
