---
layout: page
title: pal_qs4b_deploy
permalink: /pal_qs4b_deploy/
---


<br>

-------------------------------

<br>

(FDE) 


# Chapter 1 — Published chatbot inside Foundry
## Self-contained diagram brief

### 1. Purpose

Show how a user **opens and uses an already-published chatbot inside Foundry**, without starting a developer workspace, notebook, or local web server.

**Example:** `QS4_TaskLookup`, published chatbot **v2.0**.

### 2. Components and locations

| Component | Location | Responsibility |
|---|---|---|
| User and browser | User’s PC | Sign in, open the chatbot, submit a question, view the answer |
| Published chatbot interface | Foundry-hosted; displayed in browser | Conversation interface and execution-trace viewer |
| Agent runtime | Foundry-managed backend | Assemble requests, invoke the model, dispatch permitted tools, continue or finish |
| Language model | Platform-configured model service | Produce an answer or request a tool call |
| SQL object-query tool | Foundry backend | Execute permitted read-only queries |
| Task objects | Foundry Ontology | Supply the task records |
| Governance controls | Across the relevant boundaries | Enforce sign-in, resource access, and authorized data/model use |

**Model selected:** GPT-6.2 Astra. Its physical hosting location and provider network route were **not independently inspected** in this chapter.

### 3. Numbered runtime sequence

```text
1. User signs into Foundry.

2. User opens published QS4_TaskLookup v2.0 in View mode.

3. User submits:
   “Find task T007. Return its ID, title, and current Status.”

4. Foundry’s agent runtime sends the model:
   instructions + conversation + available tool definition.

5. Model requests the SQL object-query tool.

6. Runtime dispatches the permitted query against Task objects.

7. Query returns the matching Task data.

8. Runtime supplies the tool result to the model.

9. Model produces the final answer.

10. Foundry displays the answer and tool-call trace in the browser.
```

### 4. Suggested diagram layout

```text
USER’S PC                  FOUNDRY-MANAGED ENVIRONMENT
┌──────────────────┐       ┌──────────────────────────────┐
│ Browser          │◄─────►│ Published chatbot interface  │
│ Signed-in user   │       └──────────────┬───────────────┘
└──────────────────┘                      │
                                  ┌───────▼────────┐
                                  │ Agent runtime  │
                                  └───┬────────┬───┘
                                      │        │
                          tool request│        │model request/result
                                      ▼        ▼
                              ┌────────────┐  ┌─────────────────┐
                              │ SQL query  │  │ Configured model│
                              │ tool       │  │ service         │
                              └─────┬──────┘  └─────────────────┘
                                    │          Physical location
                                    ▼          not established here
                              ┌────────────┐
                              │ Task       │
                              │ objects    │
                              └────────────┘

Governance applies across interface, runtime, tool, and data access.
```

The model-service box can sit **beside** the Foundry boundary with its hosting marked **“not established”**. Do not draw a verified external-provider connection based solely on the model’s name.

### 5. Development/release inset—not part of each user request

```text
Builder configures instructions, model, and tools
→ publishes chatbot v2.0
→ authorized user opens that published version
```

**Editor and published View mode are different interfaces.** Opening the editor is not required for ordinary use. This account could see an **Edit** button because it had elevated resource access.

### 6. What we verified

- Published **View mode** accepted the request.
- The execution trace showed **Query objects with SQL**.
- The answer was:

```text
T007 | Review quarterly report | Not Started
```

- The checked account was **terrytaylorbonn@gmail.com**.
- Its effective chatbot role was **Owner**, inherited through the namespace/project hierarchy.
- Organization requirement: **ziptieai**.
- No chatbot-file markings were shown.
- No local development server or developer workspace was started for this test.

### 7. Important limits

- **Not a Viewer-only access test:** the tested account was an Owner.
- Chatbot-file access does **not automatically grant** access to queried data or model execution.
- Only a **read-only query tool** was configured.
- No object changes, external writeback, or background trigger were involved.
- Publishing does not mean anonymous/public access.
- A successful execution proves access for that request—not every possible query or user.

### 8. GNESX interpretation

- **N:** the conversation interface and displayed results.
- **E:** agent orchestration, query execution, and Ontology objects.
- **G:** authentication and applicable access controls.
- **S/X:** no enterprise-system boundary crossing was demonstrated. Model-provider routing remains unspecified.

**Main diagram takeaway:**

> An authorized user can use a published, Foundry-hosted chatbot directly. Foundry manages the agent execution; the developer’s workstation is not its runtime server.


<br>

-------------------------------

<br>


26.1205 (v1 26.1204)
