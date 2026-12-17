# Architecture

How the parts fit together, at the level of what each part does.

```mermaid
flowchart TB
  subgraph Sources["Where people show their work"]
    GH[GitHub]
    PA[Papers and citations]
    RP[Research profiles and lab pages]
    PR[Profiles I pick by hand]
    JB[Job boards]
  end
  subgraph Store["One place for everything"]
    DB[("Postgres + pgvector<br/>people, researchers, roles,<br/>every message and call")]
  end
  subgraph Agents["Agents"]
    SA["One agent per search<br/>(brief, rules, notebook)"]
    CS["Chief of staff<br/>(plan, chaser, replies, keep-warm)"]
    BD["Business development"]
  end
  subgraph Models["Models, each chosen by test"]
    JU[Fit judge]
    RE[Research reads]
    CR[Claim critic]
    RR[Reply reader]
  end
  Me{{"I decide"}}
  Gate{{"Send gate: I send"}}
  Out["Email and LinkedIn"]

  Sources --> DB
  DB --> SA & CS & BD
  SA --> JU & RE
  JU & RE --> Me
  Me --> Drafts["Drafts"] --> CR --> Gate --> Out
  Out -- "replies" --> RR --> DB
  Calls["Calls: transcribed and summarised"] --> DB
  Me -- "every no becomes part of the bar" --> SA
```

## The parts

**Sources.** People are found through their work: the open-source projects they build, the papers they write and build on, research profiles and lab pages, and profiles I pick by hand. Job boards show where the roles are.

**The database.** One Postgres database holds people, researchers, roles, and every message, reply and call. It is the system's memory. The CRM sits behind it as a record, not as the place where work happens.

**Search agents.** Each search has its own agent: a brief, a set of rules and a notebook. The notebook holds the founder's bar, every rejection reason and everyone already approached. A search can go quiet for weeks; when it starts again, the agent reads its notes and carries on.

**The chief of staff.** A set of jobs that works across every search: a morning plan, an afternoon check of what moved, a chaser that takes quiet conversations to a decision, a reply reader, a keep-warm list and an interview board.

**Models.** Each job has the model that won a test for it. The fit judge ranks people against the bar. Research reads summarise what a person actually works on. A critic checks every claim in a draft against the person's own record. A typed-answer model reads every reply.

**Me.** I choose who to approach, who a founder meets, and what gets sent.

**The send gate.** Every send-shaped command is blocked until I open the gate for a short window. It is a hard stop in code, not an instruction to a model.

**Scheduled jobs.** About 80 jobs run day and night: reading replies, checking new profiles, preparing calls, rebuilding the boards I work from in the morning. None of them can send.

## Loops

- **Feedback loop:** client rejections and interview feedback go back into each search's bar.
- **Evaluation loop:** models are re-tested on new client decisions, and replaced when a better one wins.
- **Follow-up loop:** every reply is read, every quiet thread comes back with a next step, and "come back in three months" comes back on the date.
