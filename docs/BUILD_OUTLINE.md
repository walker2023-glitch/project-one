# Build Outline: Voice-Capable Scheduling Assistant

**Course project:** Project 1, Personal Assistant Agent (BYU-Idaho, Agentic AI course)
**Project brief:** https://byuidatascience.github.io/agentic_ai_course/projects/project1_resources/project1_instructions.html

> **You write every line of code.** This outline tells you *what* to build, *in what order*, *how to check it* and *where to read up on it*. It deliberately contains no code, because the course rules say "no coding agents allowed" and "consult peers before AI". If you get stuck, ask a classmate first, then your own agent, and treat the official docs linked in each stage as the source of truth.

---

## 1. What you are building

A personal scheduling assistant that you can talk to by text (and later by voice).

- **Main agent** (LangChain + Gemini). This is the one you talk to. It owns your personal memory and the conversation history, and decides when to hand scheduling work to the subagent.
- **Scheduler subagent.** It reads your upcoming Canvas assignments (Canvas REST API, read-only), reads your free time from Google Calendar (through an MCP server connected with LangChain's MCP adapters), and proposes study blocks that respect your saved preferences.
- **Memory.** Files in a `memory/` folder (gitignored) that the agent can read and write. A committed `example_memory/` folder holds fake data so anyone who clones the repo can run it.
- **Conversation history.** Saved per session, so the agent remembers earlier turns after a restart.
- **Confirm before write.** The agent only creates a calendar event after you say yes, and it never deletes anything.
- **Voice layer (last).** Local Whisper turns your speech into text, and ElevenLabs turns the reply into speech. Text mode always stays available as a fallback.

## 2. How to use this outline

1. Work through the stages **in order**. Each stage has a "done when" checklist. Don't move on until every box is ticked.
2. Before each stage, open its docs links and skim the relevant section.
3. After each stage, add anything that went wrong to your **failures log** (see section 9). It becomes your Canvas reflection.
4. Commit at the end of every stage with a short message saying what now works. Small commits make it easy to undo a mistake.
5. If you are stuck for more than about 30 minutes, stop, write down what you tried, and ask a classmate. Don't burn out. The brief says so too.

## 3. Lessons from your earlier AI-Agent prototype

Your earlier repo `walker2023-glitch/AI-Agent` combined Whisper, a Gemini ReAct agent, a Google Calendar MCP server through `mcp-remote`, and ElevenLabs. That's the same shape as this project, so reuse what you learned from it. Three things went wrong there, and this plan avoids each one:

| What happened in the prototype | What to do differently here |
|---|---|
| `pyproject.toml` only listed a few packages, so a fresh clone couldn't run the voice or MCP parts. | Add **every** package you use to the project with uv, and test a fresh clone before you call a stage done (Stage 0 and Stage 8). |
| The agent could create and delete calendar events with no confirmation step. | Give the scheduler **read-only** access at first (Stage 4), and only add creating events behind a confirmation step (Stage 6). Never give it deleting. |
| The whole environment, including every API key, was passed to the MCP subprocess. | Pass the MCP server **only the variables it needs**, and nothing else (Stage 4). |

## 4. Requirement checklist

Every rubric item from the project brief, mapped to the stage that covers it.

| Rubric item (from the brief) | Where it is covered | How you prove it |
|---|---|---|
| Your own **public** GitHub repository | Stage 0 | The repo link opens for someone who isn't signed in. |
| Memory directory is in `.gitignore`; commit `example_memory/` with fake data | Stage 0, Stage 1 | Your real `memory/` folder never appears in git status as a new file; `example_memory/` is visible on GitHub. |
| **Main agent** that receives your prompt and decides what to use and what to delegate | Stage 0, Stage 5 | The main agent answers simple questions itself and hands "plan my week" to the scheduler. |
| **Personal memory**: store and retrieve your classes, goals, resume, preferences | Stage 1 | Tell it a preference, restart, and it still knows it. |
| **At least 1 subagent** | Stage 5 | The scheduler subagent, which combines Canvas and Calendar. |
| **Read and write to the file system** | Stage 1, Stage 2 | Memory tools read and write memory files; history is saved to and loaded from a session file. |
| **Persistent personal memory** | Stage 1 | Memory survives a restart. |
| **Conversation history** | Stage 2 | After a restart, it remembers what you said three turns ago. |
| **Connect to LangChain MCP** | Stage 4 | The Google Calendar MCP tools are loaded through LangChain's MCP adapters. |
| **Working agent** | Stages 1 to 7 | You can demo it end to end by text. |
| **README.md**: what it does, how to run it, its subagents, what it cannot do | Stage 8 | A classmate follows the README on a fresh clone and gets it running. |
| **Self-reflection in Canvas**: what works well, what works poorly, where it failed unexpectedly, with examples | Stage 9 | Written from your failures log. |

Voice (Stage 7) is an extra on top. It's lovely to demo, but none of the rubric items depend on it.

## 5. Suggested repo layout

Names only. Each file's contents are yours to design.

```
your-agent-repo/
├── README.md                  What it does, how to run it, its subagents, its limits
├── .gitignore                 Excludes .env, memory/, sessions/, audio leftovers
├── .env.example               Names of the required variables only, no values
├── pyproject.toml             Every dependency declared here (managed with uv)
├── uv.lock                    Lock file so a fresh clone installs the same versions
├── main.py                    Text chat loop for the main agent
├── voice_main.py              Voice chat loop (Stage 7); text mode still available
├── agent/
│   ├── main_agent.py          Creates the main agent, its prompt and its tools
│   ├── memory_tools.py        Tools that read and write your personal memory files
│   ├── history.py             Saving and loading conversation history per session
│   ├── canvas_tool.py         Read-only Canvas assignments tool
│   ├── calendar_mcp.py        Connects to the Google Calendar MCP server
│   ├── scheduler_subagent.py  The scheduler subagent, exposed as a tool
│   └── confirm.py             Confirmation step before any calendar write
├── voice/
│   ├── speech_to_text.py      Local Whisper
│   └── text_to_speech.py      ElevenLabs
├── example_memory/            Fake memory files, committed
│   ├── profile.md
│   └── preferences.json
├── memory/                    Your real memory, gitignored
├── sessions/                  Saved conversation history, gitignored
└── docs/
    └── failures_log.md        Running notes for the reflection
```

Split things differently if you like. What matters is that the subagent, memory, history, Canvas and Calendar pieces are each easy to find.

## 6. Security notes (read before Stage 0, re-check at every stage)

- **Secrets live in `.env` only.** That covers the Gemini key, the Canvas personal access token, the ElevenLabs key and any Google credentials. `.env` must be listed in `.gitignore` **before** your first commit that could include it.
- **`.env.example` lists variable names only**, with empty or obviously fake values.
- **Canvas is read-only.** Your agent only reads assignments and due dates. It never submits, edits or comments on anything. Use only Canvas's read (GET) endpoints.
- **Never log or print tokens.** Don't print `.env` values when debugging, and don't paste them into chat, issues or screenshots. If a token ever gets committed or shared, revoke it in Canvas and create a new one.
- **Least privilege for the MCP server.** Pass it only the settings it needs. Don't hand it your whole environment, which is what the prototype did.
- **Least privilege for Google.** Where possible, grant read-only Calendar scopes until Stage 6, and never grant anything that allows deleting.
- **Limit ElevenLabs spending.** Create an ElevenLabs API key restricted to text-to-speech, with a credit quota (ElevenLabs supports both).
- **Check git before pushing.** Look at what is staged. If a secret has ever been committed, removing it later doesn't remove it from git history, so treat it as leaked and rotate it.

---

## 7. The stages

### Stage 0: Setup and skeleton

**Goal:** a new public repo and a single LangChain agent with Gemini that answers "hello" from the terminal.

**Repo and environment**
1. Create a new **public** GitHub repo for this project, with a README.
2. Clone it and set it up as a uv project.
3. Write `.gitignore` **first**. Include `.env`, `memory/` (but not `example_memory/`), `sessions/`, Python caches and any audio files the voice layer will create.
4. Create `.env` locally with your Gemini key, and `.env.example` with the variable name only. Check that git ignores `.env`.
5. Use uv to add the packages you need: LangChain, its Google Gemini integration, and a library for loading `.env` files. Check that each one appears in `pyproject.toml`.

**`main.py`**
```
# 1. Load the variables from .env, and stop with a clear message if the Gemini key is missing
# 2. Create the Gemini chat model
# 3. Create an agent with that model and an empty list of tools
# 4. Loop: read what you type, send it to the agent, print the reply, quit on "exit"
```

**Done when**
- [ ] You type "hello" and get a sensible reply; "exit" closes the program cleanly.
- [ ] A missing Gemini key gives a clear error, not a stack trace.
- [ ] `git status` never lists `.env`.
- [ ] `pyproject.toml` lists every package you used.
- [ ] The repo is public and has a README (even a one-line placeholder for now).

**Common pitfalls**
- Forgetting to add `.env` to `.gitignore` before the first commit.
- Using a Gemini model name that has been retired. Check the current model names in the docs.
- An endless loop if you forget to handle "exit" or Ctrl+C.

**Read**
- uv, working on projects: https://docs.astral.sh/uv/guides/projects/
- LangChain agents: https://docs.langchain.com/oss/python/langchain/agents
- LangChain models (Gemini): https://docs.langchain.com/oss/python/langchain/models

---

### Stage 1: Personal memory (read and write files, persistent memory)

**Goal:** the agent can save and recall facts about you, and still knows them after a restart.

**Design first (on paper)**
1. Decide what memory holds: your classes, scheduling preferences (e.g. "no study after 10pm"), how long tasks usually take you (e.g. "a stats problem set takes me 3 hours"), and goals.
2. Choose a format. Markdown suits free-text notes like a profile; JSON suits structured preferences. You can use both.
3. Decide the file names, and create matching **fake** files in `example_memory/`.
4. Decide how the program picks which folder to use: real `memory/` if it exists, otherwise `example_memory/`. That way a fresh clone runs without your private data.

**`agent/memory_tools.py`**
```
# 1. Work out which memory folder to use (real memory, or example_memory as a fallback)
# 2. A "read memory" tool: reads a named memory file and returns its contents
# 3. A "list memory" tool: lists which memory files exist, so the agent knows what it can read
# 4. A "write memory" tool: saves or updates a named memory file with new information
# 5. Guard every tool so it can only touch files inside the memory folder (no paths that escape it)
# 6. Give each tool a clear description that says when the agent should use it
```

**`agent/main_agent.py`**
```
# 1. Write a system prompt: who the assistant is, that it has memory tools, and when to use them
# 2. Tell it to save information when you share something about yourself worth remembering
# 3. Tell it to check memory before answering questions about your preferences or schedule
# 4. Create the main agent with the model, the memory tools and that system prompt
```

**Done when**
- [ ] You say "Remember that I don't study after 10pm." The agent confirms, and the file in `memory/` contains it.
- [ ] You restart the program and ask "When do I not want to study?" It answers correctly from the file.
- [ ] With `memory/` removed (e.g. renamed temporarily), the program uses `example_memory/` and still runs.
- [ ] Asking it to read a path outside the memory folder fails safely.

**Common pitfalls**
- Vague tool descriptions, so the agent never decides to save anything, or saves everything.
- Overwriting the whole memory file when it should add to it.
- Letting the model choose arbitrary file paths. Restrict it to the memory folder.

**Read**
- LangChain tools: https://docs.langchain.com/oss/python/langchain/tools
- LangChain long-term memory: https://docs.langchain.com/oss/python/langchain/long-term-memory

---

### Stage 2: Conversation history

**Goal:** the agent remembers earlier turns in the same session, including after a restart.

**Understand the difference first.** *Memory* (Stage 1) is long-term facts about you that you want kept forever. *Conversation history* is the back-and-forth of one session. They are separate requirements in the rubric, so implement them separately.

**`agent/history.py`**
```
# 1. Decide what a "session" is (e.g. one run of the program, or one named conversation)
# 2. Choose where sessions are saved (a sessions/ folder, gitignored)
# 3. On start: if a saved session exists, load its earlier messages
# 4. After each turn: save the updated conversation to that session's file
# 5. Handle a missing or corrupted session file by starting fresh with a warning
```

Two reasonable approaches: use LangChain's built-in short-term memory (a checkpointer) with a storage that writes to disk, or save and reload the message list yourself as a file. The second is simpler to understand and clearly shows file reading and writing. Pick one and be ready to explain why.

**Done when**
- [ ] You say "My stats exam is on Friday." Three turns later you ask "When is my exam?" and it answers correctly.
- [ ] You quit, restart, and continue the same session; it still remembers the exam.
- [ ] Starting a new session doesn't bring back the old conversation (unless you choose to resume it).

**Common pitfalls**
- Confusing history with personal memory. Both are required separately.
- The history growing without limit on long sessions. Note this as a limitation in the README.
- Saving history that contains private details somewhere that isn't gitignored.

**Read**
- LangChain short-term memory: https://docs.langchain.com/oss/python/langchain/short-term-memory
- LangGraph persistence: https://docs.langchain.com/oss/python/langgraph/persistence

---

### Stage 3: Canvas read-only tool

**Goal:** "What's due this week?" gives a correct answer from your real Canvas courses.

**Before you start**
1. Create a Canvas personal access token in your Canvas account settings. Give it a clear purpose and, if Canvas offers it, an expiry date. Put it in `.env`; add its name to `.env.example`.
2. Find your school's Canvas web address (for BYU-Idaho, check the address you use to log in to Canvas).
3. Decide which Canvas endpoint suits you. The Assignments API lists assignments per course; the Planner API lists upcoming items across courses. Read both and choose.
4. Find out how Canvas handles **pagination**, because a long list may be split across several pages.

**`agent/canvas_tool.py`**
```
# 1. Load the Canvas address and token from .env; stop with a clear message if either is missing
# 2. Call the chosen Canvas read endpoint, sending the token the way the Canvas docs describe
# 3. Follow pagination so no assignments are missed
# 4. Keep only what the scheduler needs: course name, assignment title, due date, and whether it is submitted
# 5. Convert due dates from Canvas's time format into your local time zone (America/Denver)
# 6. Filter to a time window, such as "the next 7 days"
# 7. Handle errors clearly: bad token, no internet, Canvas down, empty list
# 8. Never print or return the token
# 9. Wrap this as a tool for the agent, with a description saying it lists upcoming Canvas assignments
```

**Done when**
- [ ] You ask "What's due this week?" and the answer matches what you see in Canvas yourself.
- [ ] Due times are in your local time zone, not UTC.
- [ ] A wrong token gives a clear "Canvas token problem" message, not a crash.
- [ ] Only read requests are made to Canvas.
- [ ] Searching your code and logs for the token finds nothing printed.

**Common pitfalls**
- Off-by-one time zone errors: Canvas returns times in UTC.
- Missing page two of the results.
- Listing assignments you've already submitted as if they were still due.
- Logging the full request, including its headers, while debugging.

**Read**
- Canvas Assignments API: https://canvas.instructure.com/doc/api/assignments.html
- Canvas Planner API: https://canvas.instructure.com/doc/api/planner.html
- Canvas API authentication (OAuth2 / access tokens): https://canvas.instructure.com/doc/api/file.oauth.html

---

### Stage 4: Google Calendar MCP (read-only first)

**Goal:** "When am I free on Thursday?" gives a correct answer from your Google Calendar, using tools loaded through LangChain's MCP adapters.

**Understand MCP first.** MCP (Model Context Protocol) is a standard way for an agent to discover and call tools provided by a separate server. LangChain's MCP adapters turn those server tools into LangChain tools.

**Choose your Calendar MCP server.** Google now publishes an official **Google Calendar MCP server**, documented on its developer site, which supports read-only scopes (including a free/busy scope). Your prototype used a bridge via `mcp-remote`. Consider Google's official one, but whichever you choose, read its setup page for its sign-in and credential steps.

**Set up Google access**
1. In Google Cloud, create or choose a project, enable the Calendar API and the Calendar MCP server, and set up the sign-in credentials as the Google docs describe.
2. Grant **read-only** Calendar scopes for now.
3. Keep any Google credential files out of git. Add them to `.gitignore` and list any needed variable names in `.env.example`.

**`agent/calendar_mcp.py`**
```
# 1. Describe how to start or reach the Calendar MCP server (which program, which settings)
# 2. Give the server only the settings it needs, not your whole environment
# 3. Connect to it with LangChain's MCP adapters client
# 4. Load the server's tools and list their names, so you know what is available
# 5. Keep only the read tools (listing calendars, listing events, free/busy); set aside any write or delete tools for now
# 6. Give the main agent the read tools
```

**Done when**
- [ ] The program starts, connects to the MCP server, and lists its tools.
- [ ] You ask "When am I free on Thursday?" and the answer matches your real calendar.
- [ ] The agent has no calendar write or delete tool at this stage.
- [ ] You have checked which environment variables the MCP server process receives, and it only gets what it needs.

**Common pitfalls**
- Handing the whole environment to the MCP subprocess (the prototype's mistake).
- Async versus sync: MCP adapters are built around asynchronous calls. Read how the adapters docs handle this and choose one style for your program.
- Time zones again: compare calendar times in your local zone.
- Sign-in pop-ups or expired credentials. Note what fixed it in your failures log.

**Read**
- LangChain MCP: https://docs.langchain.com/oss/python/langchain/mcp
- LangChain MCP adapters (GitHub): https://github.com/langchain-ai/langchain-mcp-adapters
- Configure the Google Calendar MCP server: https://developers.google.com/workspace/calendar/api/guides/configure-mcp-server

---

### Stage 5: Scheduler subagent

**Goal:** the main agent delegates "plan my week" to a scheduler subagent, which combines Canvas deadlines, Calendar free time and your memory preferences, and **proposes** study blocks.

**Design first (on paper)**
1. Decide what a proposal looks like: which assignment, which day, start and end time, and why (e.g. "due Friday, you said stats takes 3 hours").
2. Decide the rules the scheduler follows, taken from memory: study hours, maximum block length, breaks, and which days are off.
3. Decide what the scheduler **returns**: a list of proposed blocks, never a calendar change.

**`agent/scheduler_subagent.py`**
```
# 1. Write the scheduler's system prompt: its job is to propose study blocks, using Canvas, Calendar and memory
# 2. Give it the Canvas read tool, the Calendar read tools, and the memory read tools
# 3. Tell it to respect the preferences in memory, and to say so when it cannot fit everything in
# 4. Create the scheduler as its own agent
# 5. Expose the scheduler to the main agent as a single tool, with a description of when to delegate to it
```

**`agent/main_agent.py`**
```
# 1. Add the scheduler tool to the main agent's tools
# 2. Update the main agent's prompt: handle memory and general chat itself; delegate planning requests to the scheduler
# 3. Tell the main agent to present the scheduler's proposals to you and ask whether you want them added
```

**Done when**
- [ ] "Plan my week" makes the main agent call the scheduler, and you get a list of proposed study blocks.
- [ ] The proposals respect a preference stored in memory (e.g. nothing after 10pm).
- [ ] The proposals don't overlap existing calendar events.
- [ ] A general question (e.g. "What's my favourite study spot?") is answered by the main agent without calling the scheduler.
- [ ] No calendar event is created at this stage.

**Common pitfalls**
- The main agent tries to plan itself instead of delegating, or delegates everything. Fix it with clearer tool descriptions and prompts.
- The subagent invents assignments or free time. Ask it to base proposals only on tool results, and check them yourself.
- Passing the whole conversation to the subagent when it only needs the planning request.

**Read**
- LangChain subagents: https://docs.langchain.com/oss/python/langchain/multi-agent/subagents
- LangChain multi-agent overview: https://docs.langchain.com/oss/python/langchain/multi-agent

---

### Stage 6: Confirm before writing to the calendar

**Goal:** proposed study blocks are added to Google Calendar **only after you explicitly say yes**. Nothing is ever deleted.

**Design first**
1. Decide what counts as "yes": a clear, explicit confirmation, not a vague "maybe" or silence.
2. Decide what happens if the proposal changes after you saw it. The safe rule is to confirm again.
3. Decide where the check lives. It must be enforced by **your code**, not only by asking the model nicely in a prompt. The model can ignore a prompt; it can't skip a check in code.

**`agent/confirm.py`**
```
# 1. Keep the pending proposal somewhere the program controls
# 2. Show you the exact events that would be created (title, date, start and end time)
# 3. Ask for confirmation and read your answer
# 4. Only if you clearly confirm: allow the calendar create tool to run, for exactly those events
# 5. If you decline or say anything unclear: create nothing and say so
# 6. Make sure no delete tool is available to any agent
```

**Calendar access**
1. Only now, add the Calendar MCP's "create event" tool, behind the confirmation step.
2. If your Google setup allows it, grant only the scopes needed to create events, not full calendar management.

**Done when**
- [ ] You approve a proposal, and exactly those events appear in Google Calendar.
- [ ] You decline, and nothing is created.
- [ ] You answer vaguely ("maybe later"), and nothing is created.
- [ ] You try "delete my 3pm event", and the agent says it can't delete events.
- [ ] There is no way to reach the create tool without passing the confirmation step.

**Common pitfalls**
- Relying on the prompt alone ("please ask before creating events"). Enforce it in code.
- Creating duplicate events if you confirm twice.
- The confirmation showing a summary that differs from what actually gets created.

**Read**
- LangChain human-in-the-loop: https://docs.langchain.com/oss/python/langchain/human-in-the-loop
- Google Calendar, create events: https://developers.google.com/workspace/calendar/api/guides/create-events

---

### Stage 7: Voice layer (last)

**Goal:** you can speak to the main agent and hear its reply, with text mode still available.

Build this last so a voice problem can't break a working text agent.

**Set up**
1. Use uv to add the Whisper and ElevenLabs packages, plus anything needed to record and play audio. Check that they appear in `pyproject.toml`.
2. Whisper needs the `ffmpeg` tool installed on your computer (see its GitHub README).
3. Create a **restricted** ElevenLabs API key: limit it to text-to-speech and set a credit quota. Put it in `.env`; add its name to `.env.example`.

**`voice/speech_to_text.py`**
```
# 1. Record a short clip from the microphone, or accept an audio file
# 2. Transcribe it locally with Whisper
# 3. Return the text; handle silence or unclear audio gracefully
```

**`voice/text_to_speech.py`**
```
# 1. Send the agent's reply text to ElevenLabs
# 2. Play the returned audio
# 3. If ElevenLabs fails or the quota is used up, print the reply as text instead
```

**`voice_main.py`**
```
# 1. Let you choose voice or text mode at start
# 2. In voice mode: get your words from speech-to-text, pass them to the same main agent as text mode
# 3. Speak the reply with text-to-speech, and also print it
# 4. Keep the confirmation step from Stage 6 working in voice mode (a spoken "yes" must be clearly recognised, or fall back to typing)
```

**Done when**
- [ ] You speak "What's due this week?" and hear a correct spoken answer.
- [ ] Text mode still works exactly as before.
- [ ] With the ElevenLabs key removed, the program falls back to printing text.
- [ ] Voice mode can't add a calendar event without a clear confirmation.
- [ ] `pyproject.toml` lists the voice packages (the prototype missed these).

**Common pitfalls**
- Microphone permissions or missing `ffmpeg`.
- Whisper taking a long time on the first run while it downloads its model.
- Burning ElevenLabs credits on long replies or repeated tests. Keep replies short and use the quota.
- A misheard "yes" approving a calendar change. Require a clear confirmation.

**Read**
- OpenAI Whisper (GitHub): https://github.com/openai/whisper
- ElevenLabs text-to-speech API (create speech): https://elevenlabs.io/docs/api-reference/text-to-speech/convert
- ElevenLabs API keys (restrictions and credit quotas): https://elevenlabs.io/docs/overview/administration/workspaces/api-keys

---

### Stage 8: README

**Goal:** a classmate can clone your repo and run it by following the README alone.

**`README.md`**
```
# 1. What your agent does, in two or three sentences
# 2. How to run it: prerequisites (Python version, uv, ffmpeg for voice), copying .env.example to .env, which keys go there, and how to start text and voice mode
# 3. How memory works: memory/ is private and gitignored; example_memory/ is the fake stand-in
# 4. What subagents it has: the scheduler, and what it does
# 5. What it cannot do: e.g. it can't delete calendar events, it only reads Canvas, voice needs a microphone, long histories, limits of the free tiers
# 6. Security notes for users: keep secrets in .env, use a restricted ElevenLabs key
```

**Done when**
- [ ] You clone your repo into a new folder, follow only the README, copy in `example_memory/` behaviour, and it runs.
- [ ] Every package needed is in `pyproject.toml`.
- [ ] The README covers all four required points: what it does, how to run it, its subagents, what it cannot do.
- [ ] No secrets anywhere in the repo or its git history.

**Common pitfalls**
- Setup steps that only work on your machine.
- Forgetting `ffmpeg` or Google sign-in setup in the instructions.

**Read**
- uv, managing dependencies: https://docs.astral.sh/uv/concepts/projects/dependencies/

---

### Stage 9: Reflection and failures log

**Goal:** an honest, specific Canvas self-reflection written from real notes.

**`docs/failures_log.md`** (start this in Stage 0 and add to it as you go)
```
# 1. For each problem: the date, what you asked or did, what you expected, what actually happened
# 2. What caused it, if you found out
# 3. What you changed, or why you left it
```

**Reflection outline (for Canvas)**
```
# 1. What your agent does well, with a concrete example conversation
# 2. What it does poorly, with a concrete example
# 3. Where you expected it to work and it did not, with a concrete example
# 4. What you would improve next
```

**Done when**
- [ ] The reflection has at least one specific example for each of the three required points.
- [ ] Every example comes from something that really happened, recorded in your failures log.
- [ ] The reflection is submitted in Canvas (by you).

---

## 8. Milestone summary

| Stage | Milestone you can demo |
|---|---|
| 0 | Terminal chat with Gemini says hello |
| 1 | Remembers a preference across restarts |
| 2 | Remembers earlier turns in a session across restarts |
| 3 | "What's due this week?" from real Canvas |
| 4 | "When am I free on Thursday?" from Google Calendar via MCP |
| 5 | "Plan my week" gives proposed study blocks from the scheduler subagent |
| 6 | Blocks are added to the calendar only after you say yes |
| 7 | The same conversation by voice |
| 8 | A fresh clone runs from the README |
| 9 | Reflection submitted |

Stages 0 to 4 give you a working agent that meets most of the rubric. Stages 5 and 6 complete the design. Stage 7 is the bonus.

## 9. The failures log habit

Keep `docs/failures_log.md` open while you work. Whenever the agent does something surprising, wrong, slow or annoying, jot it down straight away with an example of what you typed and what it replied. These notes are the raw material for the Canvas reflection, which asks specifically where you expected it to work and it did not. It's far easier to write that from notes than from memory a week later.
