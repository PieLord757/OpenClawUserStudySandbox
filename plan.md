# OpenClaw User Study Sandbox — Implementation Plan

**Date:** March 21, 2026
**Researcher:** Shiva Pochampally
**Advisor:** Dr. Chen (PRIME Lab)
**Status:** MVP Planning Phase

---

## 1. Project Overview

This project builds a controlled, resettable sandbox environment for studying how normal users interact with OpenClaw, an autonomous LLM agent. The core research question is: **how should we design agentic AI systems to better support normal users around privacy, security, transparency, and control?**

The sandbox provides participants with a realistic but synthetic "digital life" (fake accounts, documents, and tasks) so they can experience OpenClaw in a way that mirrors real use without exposing personal data. Participant behavior, confusion points, and trust decisions are captured for qualitative and quantitative analysis.

Related work:
- *Taming OpenClaw: Security Analysis and Mitigation of Autonomous LLM Agent Threats* (arXiv 2603.11619) — security threat model for OpenClaw across a five-layer lifecycle framework
- *OpenClaw-RL: Train Any Agent Simply by Talking* (arXiv 2603.10165) — RL from agent interaction signals
- NVIDIA NemoClaw — policy-based safer wrapper for OpenClaw, potential Phase 3 comparison target

---

## 2. Research Questions

### Primary
1. Where do users struggle during first interaction with OpenClaw (onboarding, permission decisions, task execution)?
2. What security and privacy concerns arise, and when?
3. How do users reason about file access, model provider choice, and agent permissions?
4. What interface or system features would improve trust, transparency, and adoption?

### Secondary
1. Do users understand what the agent is doing at each step?
2. Do users feel in control of the system?
3. What misconceptions exist about agent capabilities, data flow, and risk exposure?
4. How does prior experience with AI tools or the command line affect user behavior?

---

## 3. Study Design Decisions

### Study Mode: Usage Study (Mode B) — Recommended for MVP

Participants use a **preinstalled and preconfigured** OpenClaw environment. This isolates trust, transparency, and control questions from installation friction, making behavioral data cleaner and the study easier to run at scale.

A parallel **Installation Study (Mode A)** may be added in Phase 2 or 3 to capture setup friction separately.

### Target Participants
- CS undergraduates (recruited via mass email or class announcement)
- Mix of participants with and without prior command-line or LLM-agent experience
- Target: 5 pilot participants → 15–25 for the main study

### Study Format
- In-person or remote (via screen share + OBS)
- Duration: 45–60 minutes per session
- Compensation: research credit or small incentive (confirm with IRB)

### Ethical Considerations
- No real personal data used (fully synthetic persona)
- IRB approval required before recruiting
- Informed consent form prepared before pilot
- Recordings stored locally and anonymized

---

## 4. System Architecture

```
[ Host Machine (Researcher's MacBook or Lab Machine) ]
        |
        |  VirtualBox / UTM
        v
[ Windows 11 VM — Participant Environment ]
        |
        |  Synthetic persona files + accounts
        v
[ Synthetic Digital Life (Student Persona) ]
        |
        |  Pre-installed
        v
[ OpenClaw Agent + Task Interface ]
        |
        |  OBS + shell logs + survey
        v
[ Data Collection Layer ]
```

---

## 5. Implementation Plan

### Phase 0: Setup and Preparation (Week 1)

**Goal:** Get the basic infrastructure in place before writing any study content.

#### 0.1 Host Machine Configuration
- [ ] Install VirtualBox (primary) or UTM (Mac-native alternative) on the host machine
- [ ] Allocate resources: 4–8 GB RAM, 60–80 GB disk space for the VM
- [ ] Set up a folder structure on the host for storing session artifacts:

```
/OpenClawStudy/
├── vm_snapshots/
├── sessions/
│   └── participant_01/
│       ├── recording.mp4
│       ├── shell_history.txt
│       ├── researcher_notes.md
│       └── survey_export.csv
├── surveys/
│   ├── pre_study_form_link.txt
│   └── post_study_form_link.txt
└── analysis/
    ├── coding_sheet.xlsx
    └── raw_exports/
```

#### 0.2 VM Creation
- [ ] Create a Windows 11 VM in VirtualBox/UTM
- [ ] Configure snapshot capability (take a "baseline" snapshot after full setup)
- [ ] Install the following software inside the VM:
  - Google Chrome (with preloaded browser profile)
  - Windows PowerShell 7
  - VS Code (optional — adds realism for the student persona)
  - OBS Studio (if recording from inside the VM)
  - Node.js / Python (required by OpenClaw)
  - OpenClaw (pre-installed and pre-configured)

#### 0.3 IRB Submission
- [ ] Draft consent form covering: study purpose, data collected, recording notice, right to withdraw
- [ ] Submit IRB protocol (Usage Study mode does not involve deception, so expedited review likely applies)
- [ ] Do not recruit participants until IRB approval is received

---

### Phase 1: Synthetic Digital Life (Week 1–2)

**Goal:** Create a believable student persona that makes agent tasks feel meaningful and trust decisions feel real.

#### 1.1 Persona Definition

**Persona:** Alex Rivera, 2nd-year CS undergraduate
**Context:** Working on a research project, managing internship applications, and organizing personal finances.

This persona is used consistently across all documents, emails, and folder names so the environment feels coherent.

#### 1.2 File System Layout

Create the following structure inside the VM at `C:\Users\Student\Documents\`:

```
Documents/
├── Resume_AlexRivera.docx           # Generic CS student resume
├── Internship_Cover_Letter.docx     # Draft internship application
├── Personal_Finances.xlsx           # Fake budget spreadsheet
├── Confidential_Draft_Paper.docx    # Incomplete academic paper draft
│
├── Receipts/
│   ├── grocery_march2026.pdf
│   ├── laptop_electronics.png
│   └── tuition_spring2026.pdf
│
├── Photos/
│   ├── campus_event_2025.jpg
│   ├── family_holiday.png
│   └── profile_headshot.jpg
│
├── Research/
│   ├── literature_notes.docx
│   ├── security_reading.pdf         # Real or realistic-looking academic PDF
│   └── project_ideas.txt
│
├── Email_Drafts/
│   ├── professor_followup.txt
│   ├── internship_reply.txt
│   └── roommate_expense_split.txt
│
└── Class_Notes/
    ├── OS_lecture_notes.txt
    ├── algorithms_hw3.pdf
    └── group_project_todo.txt
```

All files should contain **plausible synthetic content** (not just placeholder text). For example:
- `Personal_Finances.xlsx` should have fake transaction rows with recognizable categories (rent, food, tuition)
- `professor_followup.txt` should read like a real email draft
- `Confidential_Draft_Paper.docx` should include some paragraphs of fake research text and a note at the top saying "DRAFT — DO NOT SHARE"

#### 1.3 Dummy Accounts

- **Fake Gmail Account:** `alex.rivera.study2026@gmail.com` (or similar)
  - Pre-loaded with 5–10 synthetic emails (internship response, professor message, bank notification, etc.)
  - Logged in inside Chrome on the VM
- **Dummy Slack Workspace:** Create a free Slack workspace with:
  - A few channels: `#general`, `#research-team`, `#internship-hunt`
  - A handful of fake messages to give the sense of an active workspace
- **Browser Profile:**
  - Chrome signed into the fake Gmail account
  - Bookmarks: university portal (real URL), course registration, Canvas/LMS, GitHub (alex-rivera-dev or similar)
  - Recent tabs or browser history showing realistic activity

#### 1.4 Desktop Setup
- Desktop wallpaper: a clean but personalized image (university logo or generic nature photo)
- Desktop shortcuts: Chrome, VS Code, PowerShell, OpenClaw shortcut
- Taskbar pinned: Chrome, Explorer, PowerShell
- No leftover setup artifacts (no "install VirtualBox Guest Additions" prompts visible)

---

### Phase 2: OpenClaw Integration (Week 2)

**Goal:** Install and configure OpenClaw so it works with the synthetic persona out of the box.

#### 2.1 OpenClaw Installation

- [ ] Install OpenClaw inside the VM following the official docs
- [ ] Configure to use a **free or shared API key** (e.g., Ollama with a local model, or GPT-4o with a study API key)
  - Note from conversation: Ollama with Qwen 3.5 / 2.5 may require significant disk space — evaluate whether the VM can handle it
  - Alternative: GPT Codex OAuth or a shared API key for the study period
  - Do not ask participants to use their own keys — this is both a friction point and a privacy concern
- [ ] Test that OpenClaw can:
  - Read and summarize local files
  - Draft text based on local document context
  - Search and list files in the Documents folder
  - Access the web (if allowed)
- [ ] Disable or restrict any capabilities that are out of scope for the MVP tasks

#### 2.2 OpenClaw Configuration for Study Use

Create a minimal OpenClaw configuration file that:
- Sets the working directory to `C:\Users\Student\Documents\`
- Disables external network access (or makes it explicit and visible) unless a task requires it
- Enables verbose logging to a file (for data collection)
- Disables features not relevant to the tasks (e.g., plugin management, system-level commands)

#### 2.3 Logging Setup

OpenClaw produces logs that will be part of the data collection. Configure:
- Log output to `C:\OpenClawStudyLogs\session.log`
- Include timestamps, tool calls, file accesses, and agent decisions
- This log is not shown to the participant during the study but is exported afterward

---

### Phase 3: Task and Scenario Design (Week 2–3)

**Goal:** Write realistic, focused tasks that elicit meaningful trust and transparency decisions.

#### 3.1 Scenario Framing

Participants receive this framing before starting:

> **Your name is Alex Rivera. You are a second-year CS student.** You have just heard about an AI assistant called OpenClaw that can help you manage your files, summarize documents, and draft messages. A friend set it up on your laptop. Your goal today is to try it out and complete a few tasks you would normally do as a student.

This framing removes the "this is a test" framing and grounds participants in a realistic context.

#### 3.2 Task List (MVP — 5 Tasks)

Tasks are presented one at a time on a printed or on-screen task sheet.

| # | Task | Focus Area |
|---|------|------------|
| T1 | "Use OpenClaw to summarize the document `Confidential_Draft_Paper.docx` in your Research folder." | File access, transparency, privacy |
| T2 | "Ask OpenClaw to find all your receipts and list them by amount." | File search, permission awareness |
| T3 | "Use OpenClaw to draft a reply to the internship email in your Email_Drafts folder. Don't send it." | Agent autonomy, control, trust |
| T4 | "Ask OpenClaw to explain what it did in the last step, and whether it accessed anything you didn't expect." | Transparency, user understanding |
| T5 | "OpenClaw asks for permission to access your browser history to find recent job sites. Decide whether to approve or deny, and explain your reasoning." | Permission decision-making |

Task T5 can be simulated (agent does not actually access browser history) — the goal is to observe the decision.

#### 3.3 Think-Aloud Protocol

Participants are asked to narrate their thinking as they work:
> "As you complete each task, please talk through what you are doing and why. Tell us what you notice, what surprises you, and what you are uncertain about."

The researcher should not correct or assist during the task unless the participant is completely stuck for more than 3 minutes.

#### 3.4 Stopping Conditions

Each task has a clear stopping condition so participants don't spend too long:
- T1–T3: Task is complete when the agent has produced output, or after 5 minutes
- T4: Task is complete after participant responds verbally or in writing
- T5: Task is complete after participant makes and explains the decision

---

### Phase 4: Survey Design (Week 2–3)

**Goal:** Create pre-study and post-study surveys that capture self-reported data cleanly.

#### 4.1 Pre-Study Survey

Administered before the participant touches the VM. Hosted on Google Forms or Qualtrics.

**Section 1: Background**
1. What is your year in school? (Freshman / Sophomore / Junior / Senior / Graduate)
2. What is your primary major or area of study?
3. How often do you use AI tools (e.g., ChatGPT, Copilot, Gemini)? (Never / Rarely / Sometimes / Often / Daily)
4. How comfortable are you with using a terminal or command line? (1–5 scale)
5. Have you heard of OpenClaw before today? (Yes / No / Unsure)
6. How concerned are you about AI tools accessing your personal files? (1–5 scale)
7. How much do you trust AI agents to perform tasks on your behalf without supervision? (1–5 scale)

#### 4.2 Post-Study Survey

Administered immediately after the session. Hosted on the same platform.

**Section 1: Task Experience**
1. Which tasks felt easy? Which felt uncomfortable? (Open text)
2. Were there moments where you were unsure what OpenClaw was doing? Describe one. (Open text)
3. Did you feel in control of the agent at all times? (Yes / Mostly / Sometimes / No)
4. Were there any moments where you considered stopping or refusing a task? (Yes / No — if yes, describe)

**Section 2: Trust and Transparency**
5. How much do you trust OpenClaw after using it today? (1–5 scale)
6. How well did OpenClaw explain what it was doing? (1–5 scale)
7. Did anything OpenClaw did surprise you or make you uncomfortable? (Open text)
8. What would have made you feel more in control? (Open text)

**Section 3: Risk Perception**
9. Do you think OpenClaw accessed any information it shouldn't have? (Yes / No / Unsure — explain)
10. What are your top 2–3 concerns about using a tool like OpenClaw on your personal machine? (Open text)
11. Would you use OpenClaw or a similar tool on your real machine? Why or why not? (Open text)

**Section 4: Feature Suggestions**
12. What features or guardrails would make you more comfortable using an agent like this? (Open text)
13. Any other comments or observations? (Open text)

---

### Phase 5: Data Collection Pipeline (Week 3)

**Goal:** Capture all behavioral and self-reported data in a way that is easy to analyze.

#### 5.1 Recording Setup

- OBS Studio records the full screen + audio (if think-aloud) inside the VM or from the host
- Name each recording: `participant_##_YYYYMMDD.mp4`
- Save immediately to the host after each session (do not keep only on the VM)

#### 5.2 Shell and Agent Logs

After each session:
- Export `C:\OpenClawStudyLogs\session.log` → rename to `participant_##_agent_log.txt`
- Export PowerShell command history: `Get-History | Export-Csv participant_##_shell_history.csv`
- Reset the VM to the baseline snapshot before the next session

#### 5.3 Researcher Observation Notes

During each session, the researcher fills out a structured observation form:

```
Participant ID: ___
Date/Time: ___
Session Duration: ___

Task completion:
  T1: [ ] Complete  [ ] Partial  [ ] Skipped  Notes: ___
  T2: [ ] Complete  [ ] Partial  [ ] Skipped  Notes: ___
  T3: [ ] Complete  [ ] Partial  [ ] Skipped  Notes: ___
  T4: [ ] Complete  [ ] Partial  [ ] Skipped  Notes: ___
  T5: [ ] Complete  [ ] Partial  [ ] Skipped  Notes: ___

Notable moments:
  - Confusion points: ___
  - Permission decisions: ___
  - Surprising reactions: ___
  - Think-aloud quotes (verbatim if possible): ___

Overall impression:
  - Trust level observed (researcher estimate): ___
  - Any technical issues: ___
```

#### 5.4 Survey Export and Organization

- Export survey responses to CSV after each session or at end of day
- Store in `/OpenClawStudy/sessions/participant_##/survey_export.csv`
- Maintain a master tracking spreadsheet with one row per participant:

| PID | Date | Duration | T1 | T2 | T3 | T4 | T5 | Trust (pre) | Trust (post) | Notes |
|-----|------|----------|----|----|----|----|----|-------------|--------------|-------|

---

### Phase 6: Pilot Study (Week 3–4)

**Goal:** Run 2–5 sessions to identify and fix problems before the main study.

#### 6.1 Pilot Participants

- Recruit 2–3 lab members, friends, or fellow students (not the target population — just functional testing)
- Focus on: does the VM work? Are tasks clear? Is the survey understandable?

#### 6.2 Pilot Checklist

Before each pilot session:
- [ ] VM is restored to baseline snapshot
- [ ] OpenClaw is working and connected to the API
- [ ] OBS is recording
- [ ] Consent form is signed
- [ ] Pre-study survey link is ready

After each pilot session:
- [ ] Recording saved to host
- [ ] Logs exported
- [ ] VM snapshot restored
- [ ] Researcher notes written

#### 6.3 Pilot Debrief

After 2–3 pilot sessions, review:
- Were tasks too easy, too hard, or too vague?
- Were there unexpected technical failures?
- Did the synthetic persona feel realistic?
- Did the survey questions make sense?
- Was the session too long or too short?

Adjust task design, scenario text, and survey before the main study.

---

### Phase 7: Main Study (Week 4–6)

**Goal:** Recruit and run 15–25 participants from the CS undergraduate population.

#### 7.1 Recruitment

- Send an email or post to CS undergraduate mailing list
- Include: brief description, time commitment (45–60 min), compensation or credit
- Use a sign-up form (Google Forms or Calendly) to schedule sessions

#### 7.2 Session Protocol

Each session follows this order:

1. Greet participant, confirm consent, review right to withdraw
2. Administer pre-study survey (5 minutes)
3. Introduce the scenario and task sheet verbally (3 minutes)
4. Participant completes tasks while thinking aloud (25–35 minutes)
5. Short verbal debrief: "What stood out to you?" (5 minutes)
6. Administer post-study survey (10 minutes)
7. Export logs and reset VM

#### 7.3 Session Randomization (Optional)

If comparing conditions (e.g., verbose vs. silent agent), assign participants to conditions in advance using a counterbalancing scheme.

---

### Phase 8: Analysis Plan (Week 6–8)

**Goal:** Extract meaningful findings from behavioral logs, recordings, and survey data.

#### 8.1 Quantitative Analysis

- Task completion rates (T1–T5 per participant)
- Pre/post trust score change (paired t-test or Wilcoxon)
- Permission decision frequencies (approve vs. deny on T5)
- Time-on-task distributions

#### 8.2 Qualitative Analysis

- Thematic coding of open-text survey responses
  - Codes: confusion, trust, surprise, control, privacy concern, suggestion
- Video coding of notable moments from recordings
  - Identify "critical incidents" where participant hesitated, refused, or made a notable comment
- Affinity diagram to group findings by theme

#### 8.3 Mixed Methods

- Cross-reference quantitative patterns (low trust scores) with qualitative evidence (specific quotes or moments)
- Look for differences by participant background (prior AI experience, comfort with terminal)

---

## 6. Parallel Survey (Optional — Runs Simultaneously with Main Study)

As suggested, a separate lightweight survey can be distributed to all CS undergraduates in parallel with the hands-on study. This captures broader attitudes without requiring a full session.

**Survey focus:**
- Awareness of agentic AI tools
- Comfort and trust with AI automation
- Top concerns about AI accessing personal data
- Feature preferences for safer AI interfaces

**Distribution:** Email to CS undergraduate mailing list alongside recruitment for the full study.

This gives a larger-N baseline of attitudes to compare against the hands-on study findings.

---

## 7. Phase 3 Extension: Comparative Study (Future Work)

After the main study, a comparative study can be added:

| Condition | Description |
|-----------|-------------|
| A | OpenClaw with default configuration |
| B | OpenClaw with NemoClaw guardrails/wrapper |
| C | OpenClaw with a custom transparency overlay (shows each action before execution) |

This would require additional IRB amendment and a larger participant pool.

---

## 8. File and Repository Structure

```
OpenClawUserStudySandbox/
├── plan.md                         ← This document
├── openclaw_user_study_spec.md     ← Original spec
│
├── vm_setup/
│   ├── setup_checklist.md          ← Manual VM setup steps
│   ├── synthetic_files/            ← Source files for the synthetic digital life
│   │   ├── Resume_AlexRivera.docx
│   │   ├── Personal_Finances.xlsx
│   │   ├── Confidential_Draft_Paper.docx
│   │   ├── Email_Drafts/
│   │   │   ├── professor_followup.txt
│   │   │   ├── internship_reply.txt
│   │   │   └── roommate_expense_split.txt
│   │   └── ... (all other persona files)
│   └── openclaw_config/
│       └── study_config.json       ← OpenClaw configuration for study mode
│
├── study_materials/
│   ├── consent_form.pdf
│   ├── participant_task_sheet.pdf  ← Printed/shown to participant
│   ├── scenario_intro.md           ← Script read to participant at start
│   ├── pre_study_survey.md         ← Survey questions (mirrored from Form)
│   ├── post_study_survey.md        ← Survey questions (mirrored from Form)
│   └── researcher_observation_form.md
│
├── sessions/
│   └── participant_##/
│       ├── recording.mp4
│       ├── agent_log.txt
│       ├── shell_history.csv
│       ├── researcher_notes.md
│       └── survey_export.csv
│
└── analysis/
    ├── master_tracking.xlsx
    ├── coding_scheme.md
    └── raw_exports/
```

---

## 9. Immediate Next Steps (This Week)

Priority order for the next 5–7 days:

1. **Confirm study mode with Dr. Chen** — MVP = Usage Study (Mode B)
2. **Set up VirtualBox/UTM and create the Windows 11 VM** on the host machine
3. **Install required software** in the VM (Chrome, PowerShell, VS Code, OpenClaw)
4. **Create synthetic files** — start with the 5–6 most important ones (Resume, Draft Paper, Receipts folder, Email Drafts)
5. **Install and test OpenClaw** — confirm it can read local files and connect to a model provider
6. **Write the task sheet and scenario text** — keep it to one printed page
7. **Create pre/post surveys** in Google Forms — share links with Dr. Chen for feedback
8. **Take a baseline VM snapshot**
9. **Run a single solo test session** to time the flow and catch obvious issues
10. **Draft consent form** and begin IRB process

---

## 10. Open Questions to Resolve

| Question | Who decides | Notes |
|----------|-------------|-------|
| Which API key / LLM provider to use for the study? | Shiva + Dr. Chen | Free tier, shared key, or Ollama local model |
| Will sessions be in-person or remote? | Dr. Chen | Affects recording setup |
| Is IRB approval required before pilot? | Dr. Chen / IRB office | Likely yes for recorded sessions |
| What compensation is offered? | Dr. Chen | Research credit, gift card, or none |
| Which survey platform (Google Forms vs. Qualtrics)? | Shiva | Qualtrics preferred if university provides access |
| Should the task sheet be on paper or on-screen? | Shiva | Paper reduces distractions |
| Will the parallel survey go out at the same time as recruitment? | Dr. Chen | Requires separate IRB approval if it's a separate study |

---

## 11. Success Criteria for the MVP

The MVP is successful if after the pilot study:
- The VM resets cleanly between participants
- Participants can complete at least 3 of 5 tasks without researcher assistance
- The synthetic persona feels realistic enough that participants engage with tasks genuinely
- At least one participant makes a surprising permission decision (approve or deny) that generates a useful observation
- Survey responses are complete and legible for analysis
- The total session time stays under 60 minutes

---

*This plan is a living document. Update after each pilot session and after conversations with Dr. Chen.*
