# CareLoop: care that follows you home

**An AI voice agent that calls every patient after they leave the hospital, in their language, on
behalf of their care team.** It teaches the care plan, has the patient say it back, catches the
gaps, and puts anything that needs a person on the care team's list with the patient's own words
and a suggested next step.

Built in a weekend for **HackTN 2026** (Oracle × Hackathons International), prompt #2: *Health
Access, Equity & Experience*. Pitched live with a real phone-style demo call on October 19, 2026.

## The problem

When patients go home from the hospital, follow-up depends on how much time the care team has.
Nurse call programs reach about half of patients, and families who call in with questions often
can't get through. The people left out tend to face the most barriers: older adults without
smartphones, people with limited English, people living alone. Problems one conversation would
catch, like a doubled medicine or a skipped dressing change, turn into emergencies.

**How might we give every patient going home consistent, two-way follow-up by phone, without
adding staff?**

**Watch the pitch and live demo (6 min):**

https://github.com/user-attachments/assets/9989caab-a25d-463d-a608-21a6271a580b

*[Full-quality version (160 MB download)](https://github.com/jexiao8211/careloop/releases/download/hacktn-2026/careloop-pitch-hacktn-2026.mp4)*

## What we built

- **Voice agent.** Speech to text on OCI Speech, the conversation on Cohere Command A through OCI
  Generative AI, and a natural voice served from the VM. Every call opens with an AI disclosure,
  confirms identity before any health question, offers a person at any time, and stops with a
  911 script on emergency phrases. English and Spanish.
- **Agents that work the schedule on their own.** Two calls at a time; the care team watches them
  live (step, running summary, timer), then gets the hand-off.
- **Care-team app.** One worklist: calling now, needs review (by severity, with the agent's
  suggested next step), stable. A patient page with the recovery day, the 30-day call plan, and
  the quotes behind each flag.
- **Data layer.** Patients, call results and flag-to-next-step rules behind a small REST API.

### How a call works

```mermaid
flowchart LR
  A[1. Schedule picks a patient by risk and recovery day] --> B[2. Agent calls: AI disclosure, identity check]
  B --> C[3. Listen: OCI Speech to text]
  C --> D[4. Think: Cohere on OCI Generative AI runs the call script]
  D --> E[5. Speak: voice back to the patient]
  E --> C
  D --> F[6. End of call: signals extracted as JSON]
  F --> G[Care-team worklist: flags, quotes, next step]
```

### The demo

Elena, in her seventies, goes home two days after back surgery. She lost her care packet, nobody
told her to change the dressing, she doubled up on acetaminophen without knowing her pain pill
already contains it, and she didn't restart her blood thinner because it cost $200. On day two
the agent calls, teaches the dressing change and has her say it back, catches the doubled
acetaminophen, hears about the $200 and flags it. Her row lands on the care team's list with
three flags and the next step already written.

All patients in the demo are synthetic.

## The app in action

![Ava calling five patients at once: live call cards fill in, the worklist re-sorts, and Elena's page shows what Ava heard](docs/careloop-calls.gif)

*Reset demo starts Ava's morning round (5x speed). Each card shows the call's step and a live recap, finished calls drop into Needs review or Stable, and the end opens Elena's page: the blood thinner she skipped over cost, and Ava's suggested next steps. The agent's words here are replayed from a recorded rehearsal call, because the hackathon's free cloud AI access has ended; the pitch video above shows the calls running live. All patients are synthetic.*

![CareLoop care-team app: worklist, a patient page, and the agent page](docs/careloop-demo.gif)

*The care-team app on synthetic patients: the worklist, a patient page with what the agent heard and its suggested next steps, and the agent page.*

## Responsible AI

The system organizes information for human review. It does not diagnose, change treatment or
make clinical decisions; the care team does. Every call says it is an AI, offers a person on
request, and ends on emergency phrases with a 911 script. Synthetic data only.

## Tech

Python, FastAPI, OCI Compute, OCI Speech, OCI Generative AI (Cohere Command A), SQLite (JSON
documents), vanilla JS care-team app. Telephony through Twilio was wired but not exercised.

## Team

- **Jerry Xiao**: product, research and pitch; demo and integration
- **Rohit Venkat**: voice agent
- **I-Min Steven Chen**: care-team app
- **Stephen Senft**: data layer

The team's code repository is maintained by Rohit Venkat.
