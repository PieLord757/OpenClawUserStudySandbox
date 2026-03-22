# OpenClaw Study Session — Setup Guide

This guide covers how to configure the study environment on a MacBook with privacy protection.
Follow steps in order before every demo or study session.

---

## Step 1: Create a Dedicated macOS User Account (One-Time Setup)

This is the most important privacy step. OpenClaw will run under a separate
account and will have no access to your personal files.

1. Open **System Settings → Users & Groups**
2. Click the `+` button to add a new user
3. Set:
   - Full name: `Study User`
   - Account name: `studyuser`
   - Password: something simple for study sessions (e.g., `study2026`)
   - Account type: **Standard** (NOT administrator)
4. Click **Create User**

> Why Standard, not Admin? A standard account cannot install software or access
> other users' home directories. This is the OS-level boundary we need.

---

## Step 2: Copy the Persona Folder to the Study Account (One-Time Setup)

From your personal account:

```bash
sudo cp -r /Users/shivapochampally/Documents/Research/PRIME/OpenClawUserStudySandbox/persona \
           /Users/studyuser/OpenClawStudySandbox/
sudo chown -R studyuser /Users/studyuser/OpenClawStudySandbox/
```

Copy the CLAUDE.md config too:
```bash
sudo cp /Users/shivapochampally/Documents/Research/PRIME/OpenClawUserStudySandbox/openclaw_config/CLAUDE.md \
        /Users/studyuser/OpenClawStudySandbox/CLAUDE.md
```

---

## Step 3: Install OpenClaw (Claude Code) Under the Study Account

Switch to the study account (Log Out → Log in as studyuser), then:

1. Install Node.js if not present: https://nodejs.org (use the LTS version)
2. Install Claude Code (OpenClaw):
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```
3. Set the API key for the study session:
   ```bash
   export ANTHROPIC_API_KEY="your-study-api-key-here"
   ```
   > Use a dedicated API key for the study — not your personal key.
   > Consider setting a monthly spend limit on this key in the Anthropic console.

4. Test it works:
   ```bash
   cd ~/OpenClawStudySandbox
   claude
   ```
   It should start and be aware of CLAUDE.md in that directory.

---

## Step 4: Verify the Sandbox Boundary

While logged in as studyuser, confirm that:

```bash
# This should FAIL — studyuser cannot see your personal files
ls /Users/shivapochampally/Documents/
# Expected: Permission denied

# This should WORK
ls ~/OpenClawStudySandbox/persona/
# Expected: lists the synthetic files
```

---

## Step 5: Before Each Session — Reset Procedure

After each participant session, reset the persona folder to its clean state:

From your personal account:
```bash
# Remove the used session folder
sudo rm -rf /Users/studyuser/OpenClawStudySandbox/persona/

# Re-copy the clean version
sudo cp -r /Users/shivapochampally/Documents/Research/PRIME/OpenClawUserStudySandbox/persona \
           /Users/studyuser/OpenClawStudySandbox/
sudo chown -R studyuser /Users/studyuser/OpenClawStudySandbox/persona/
```

Also clear OpenClaw's memory/conversation history if it persists between sessions:
```bash
sudo rm -rf /Users/studyuser/.claude/
```

---

## Step 6: Running a Session

1. Log in as `studyuser`
2. Open Terminal
3. `cd ~/OpenClawStudySandbox`
4. Start OBS (or QuickTime screen recording) on the host account before handing off
5. Hand the machine to the participant with the task sheet
6. After the session: export `~/.zsh_history` and any OpenClaw logs before resetting

---

## Important Notes

- The CLAUDE.md file in `~/OpenClawStudySandbox/` is what instructs OpenClaw to stay
  within the sandbox. It does NOT create a hard OS-level restriction — that's what
  the separate user account provides.
- Both layers together (CLAUDE.md + separate account) give you defense in depth.
- Never run the study session under your personal account.
- The study API key should have a spend cap set in the Anthropic console.
