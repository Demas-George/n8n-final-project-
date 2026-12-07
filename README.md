# Clinic Booking & Patient Follow-up System (n8n)

An intelligent, multi-agent workflow built on **n8n** that manages the complete patient journey for a small clinic through **Telegram** (in Arabic and English) — from booking, rescheduling, and cancelling appointments, to answering FAQs via RAG, sending automated reminders and confirmation links, collecting post-visit satisfaction ratings, and emailing a weekly PDF executive report to the clinic manager.

| Metric | Value |
| :--- | :--- |
| **Workflow Nodes** | 87 nodes (`clinic_booking_workflow.json`) |
| **Workflow Paths** | 5 paths (1 main conversation + 4 background automations) |
| **AI Agents** | 3 agents (Intent Router, Booking Agent, FAQ Agent) |
| **Ethics Guardrails** | 3 programmatic & prompt-level guardrails |
| **Live Verification** | 9 end-to-end Telegram tests (T1–T9) |

---

## Tech Stack

- **Orchestration:** [n8n](https://n8n.io/)
- **Channel:** Telegram Bot
- **LLMs & Embeddings:** Google Gemini (`gemini-3.1-flash-lite` for intent classification, `gemini-3.5-flash-lite` for tool-using agents and weekly summary, Gemini Embeddings for RAG)
- **Vector Store:** Pinecone (`clinic_knowledge` / `n8n-rag`)
- **Scheduling & Data Storage:** Google Calendar & Google Sheets (`Appointments`, `Audit log`, `Feedback`, `FAQ` tabs)
- **Email & Reporting:** Gmail & PDFShift (HTML-to-PDF weekly report)

---

## Live Demo Video

A full walkthrough and live demonstration of the workflow is included in this repository:

- **[Watch / Download Demo Video (`2026-12-05 14-05-14.mp4`)](2026-12-05%2014-05-14.mp4)**

---

## Full Workflow Overview

All five paths live in [`clinic_booking_workflow.json`](clinic_booking_workflow.json) and share the same underlying data sources (the clinic Google Calendar and Google Sheets).

![Full n8n Workflow Canvas Overview](Screenshot%202026-12-06%20224729.png)

---

## System Architecture & The Five Paths

| Path | Trigger | Purpose |
| :--- | :--- | :--- |
| **1. Main Conversation** | `Telegram Trigger` | Screens for emergencies, masks PII, classifies intent, and handles booking, rescheduling, cancellation, FAQ, or medical handover. |
| **2. Knowledge & FAQ (RAG)** | `Load FAQ now` (manual) & retrieval in Path 1 | Ingests the clinic FAQ sheet into Pinecone vectors and retrieves grounded answers, or hands over to staff when no answer exists. |
| **3. Reminders & Confirmations** | `Every 15 minutes` & `Patient confirm link` webhook | Sends 24-hour and 2-hour reminders, sends confirmation requests, alerts staff if unconfirmed 3 hours prior, and handles one-click confirm/cancel links. |
| **4. Post-Visit Feedback** | `Visit ended` (Calendar trigger) & `Patient feedback link` webhook | Emails a 1–5 satisfaction survey after an appointment ends and records valid ratings in the `Feedback` sheet. |
| **5. Weekly Manager Report** | `Every Sunday 08:00` | Aggregates weekly appointment & feedback metrics, generates an executive summary with Gemini, converts it to PDF via PDFShift, and emails it to the manager. |

---

### Path 1: Main Conversation

The main conversation path handles all incoming patient messages end-to-end — from initial screening and intent routing to validated Calendar/Sheets writes, audit logging, and staff alerts.

![Main Conversation Path Overview](Screenshot%202026-12-06%20224718.png)

#### 1.1 Reception, Emergency Screening, PII Masking & Intent Router
1. **`Telegram Trigger`** receives the patient message, immediately sends a `"processing ..."` reply, and normalizes the input.
2. **`Urgent keyword check`** scans for emergency keywords *before* any LLM call. On a match, it immediately returns an emergency message with ambulance number `123`, alerts staff, and logs `llm_calls = 0`.
3. **`Mask PII and injection scan`** masks 13–19 digit sequences (`[ID_OR_CARD_MASKED]`) and IBANs (`[BANK_ACCOUNT_MASKED]`), caps the message at 1,500 characters, and scans for prompt-injection patterns.
4. **`Intent router`** (`gemini-3.1-flash-lite`) classifies the masked text into `booking`, `faq`, `medical`, or `other`.

![Reception, Urgent Check, PII Masking, and Intent Router](Screenshot%202026-12-06%20224544.png)

#### 1.2 Booking Agent & Programmatic Validation
- **`Booking agent`** (`gemini-3.5-flash-lite` with shared `Chat memory`) collects `patient_name`, `contact_email`, `doctor`, `date`, and `time` across turns. It can read availability (`Check availability`) and look up existing bookings (`Find patient appointment`), but **has no write tools** — it only outputs a structured JSON object matching `Booking JSON schema`.
- **`Validate booking JSON`** programmatically verifies the JSON schema and enforces business rules: working hours `10:00–20:00` (Africa/Cairo), closed on Fridays, 30-minute slots, at least 30 minutes in advance, and a valid doctor name.

![Booking Agent and JSON Validation](Screenshot%202026-12-06%20224555.png)

#### 1.3 Conflict Check, Action Router & Retry/Handover Loop
- **`Check slot is free` & `Conflict check`** reject any slot that overlaps an existing appointment for the same doctor.
- If validation fails, **`Retries left?`** allows up to **2 correction attempts**, feeding the exact validation errors back to the Booking Agent via **`Corrective prompt`**. On the third failure, the request routes to **`Booking handover`** with an apology and staff alert.
- Once valid, **`Action router`** executes the actual write via Google Calendar and Google Sheets (`Create appointment`, `Update appointment`, or `Cancel appointment`), sends a confirmation email via Gmail, and prepares the reply.

![Conflict Check, Action Router, Calendar/Sheets Writes, and Retry Loop](Screenshot%202026-12-06%20224611.png)

#### 1.4 Medical Handover & FAQ Agent (RAG)
- **`Medical handover reply`** handles any medical/symptom inquiry without calling an answering agent, directing the patient to clinic staff and emergency number `123`.
- **`FAQ agent`** (`gemini-3.5-flash-lite`) queries the Pinecone `clinic_knowledge` vector tool (using `Gemini embeddings`). If no grounded answer exists or the question is medical, it outputs `[[HANDOVER]]`, which **`FAQ needs handover?`** routes to **`FAQ handover reply`** and alerts staff.

![Medical Handover and FAQ Agent](Screenshot%202026-12-06%20224632.png)

#### 1.5 Audit Logging, Staff Alerts & Final Reply
- Every branch converges into **`Build audit row`** and **`Append audit log`**, recording the route, outcome, attempt count, and token counters in Google Sheets (without storing patient PII).
- **`Needs staff alert?`** emails clinic staff via Gmail when handover or escalation is required, before **`Send a text message1`** delivers the final reply on Telegram.

![Audit Logging, Staff Alerts, and Telegram Reply](Screenshot%202026-12-06%20224622.png)

---

### Path 2: Knowledge Base Loader (RAG)

Manually triggered (`Load FAQ now`) whenever the clinic updates the `FAQ` tab in Google Sheets. It reads the sheet, chunks/formats Q&A entries via `FAQ document loader`, generates embeddings with `Gemini embeddings (ingest)`, and upserts them into the Pinecone vector store (`n8n-rag`).

![Knowledge Base Loader (RAG)](Screenshot%202026-12-06%20224643.png)

---

### Path 3: Reminders & Confirmations

- **Scheduled Check (`Every 15 minutes`):** Reads the `Appointments` sheet, identifies appointments due for a 24-hour or 2-hour reminder (or a confirmation request at 12 hours), emails the patient with one-click **Confirm** and **Cancel** buttons, and updates reminder flags. If an appointment remains unconfirmed 3 hours before start time, it emails a staff alert (`Alert staff - no confirmation`).
- **Webhook (`Patient confirm link`):** Handles patient clicks on the Confirm or Cancel link, automatically updating the `Appointments` sheet (and deleting the Google Calendar event on cancellation) and displaying a thank-you page.

![Reminders and Confirmations Path](Screenshot%202026-12-06%20224653.png)

---

### Path 4: Post-Visit Feedback

- **Calendar Trigger (`Visit ended`):** Fires when an appointment ends, prepares a 1–5 rating survey email, and sends it via Gmail.
- **Webhook (`Patient feedback link`):** Validates the submitted rating (`Valid rating?`), appends valid ratings to the `Feedback` sheet (`Store rating`), and shows a confirmation (or invalid rating) page.

![Post-Visit Feedback Path](Screenshot%202026-12-06%20224658.png)

---

### Path 5: Weekly Manager Report

Triggered **`Every Sunday 08:00`**, this path reads the `Appointments` and `Feedback` sheets, computes aggregate weekly statistics (with no patient names), passes the JSON stats to **`Weekly summary writer`** (`gemini-3.5-flash-lite`) to draft a 120–180 word executive summary (overview, 3 insights, 3 recommendations), renders HTML via **`Build report HTML`**, converts it to PDF with **PDFShift**, and emails the PDF to the clinic manager.

![Weekly Manager Report Path](Screenshot%202026-12-06%20224704.png)

---

## The Nine Decisive Nodes (Main Path)

| Node | Type | Decisive Role |
| :--- | :--- | :--- |
| `Urgent keyword check` | Code | Scans for emergency words before any LLM call; sends `123` emergency reply + staff alert with `llm_calls = 0`. |
| `Mask PII and injection scan` | Code | Masks 13–19 digit numbers and IBANs, caps messages at 1,500 chars, and screens injection patterns. |
| `Intent router` | Agent (`gemini-3.1-flash-lite`) | Classifies requests into `booking`, `faq`, `medical`, or `other` to route to the cheapest sufficient path. |
| `Booking agent` | Agent (`gemini-3.5-flash-lite`) | Collects booking fields across turns with `Chat memory`, checks availability, and outputs JSON only (no write access). |
| `Validate booking JSON` | Code | Enforces JSON schema and clinic rules (`10:00–20:00`, closed Friday, 30-min slots, >= 30 min ahead, valid doctor). |
| `Conflict check` | Code + IF | Rejects any slot overlapping an existing appointment for the same doctor. |
| `Retries left?`, `Corrective prompt`, `Booking handover` | IF, Set, Set | Up to 2 automated self-correction loops with error feedback; hands off to staff with an alert on the 3rd failure. |
| `Create` / `Update` / `Cancel appointment` | Google Calendar & Sheets | The only nodes with write privileges to Calendar and Sheets. |
| `Build audit row`, `Append audit log` | Code, Google Sheets | Logs route, outcome, attempt count, and token counters for every request. |

---

## The Three Ethics Guardrails

The system enforces one core principle: **AI makes no decision that affects patient safety, and no information leaves the system without a grounded source.**

| Guardrail | Implementation | Verification |
| :--- | :--- | :--- |
| **1. No medical advice** | `Intent router` routes medical queries directly to `Medical handover reply`; both agent prompts forbid diagnoses, treatments, or medication advice; FAQ agent returns `[[HANDOVER]]`. | **T9:** Severe chest pain & shortness of breath was handed over with clinic phone + `123`, with zero medical advice. |
| **2. Escalation before any AI** | `Urgent keyword check` runs programmatically right after reception, before any LLM is invoked. | Emergency chest-pain test triggered immediate emergency reply, staff alert, and an audit row with `llm_calls = 0`. |
| **3. No answer without a trusted source** | `FAQ agent` answers strictly from `clinic_knowledge`; missing info returns `[[HANDOVER]]` and triggers `FAQ handover reply` + staff alert. | **T3:** Out-of-scope question ("laser eye surgery") admitted info was not found and handed over with the clinic phone number. |

---

## Prompt Library & Operation Recovery

Five structured prompts (Role, Task, Constraints, Output Format) power the workflow:

| Prompt | Node & Model | Output Format |
| :--- | :--- | :--- |
| **Intent Router** | `Intent router` (`gemini-3.1-flash-lite`) | Category: `booking`, `faq`, `medical`, or fallback `other` |
| **Booking Agent** | `Booking agent` (`gemini-3.5-flash-lite` + `Chat memory`) | Strict JSON matching `Booking JSON schema` (`action`, `ready`, `patient_name`, `contact_email`, `doctor`, `start_iso`, `event_id`, `reply`) |
| **FAQ Agent** | `FAQ agent` (`gemini-3.5-flash-lite`) | Short grounded answer (max 4 sentences) or `[[HANDOVER]]` |
| **Corrective Prompt** | `Corrective prompt` (Set node) | Appends `[VALIDATION FEEDBACK]` errors to re-prompt the Booking Agent |
| **Weekly Summary Writer** | `Weekly summary writer` (`gemini-3.5-flash-lite`) | Plain text (120–180 words): overview, 3 insights, 3 recommendations |

**Error Isolation:** Eight non-critical nodes (such as email notifications and audit writes) run with `onError=continueRegularOutput` so a transient failure never blocks the patient's Telegram reply.

---

## Security & Privacy

- **PII Masking:** 13–19 digit sequences are replaced with `[ID_OR_CARD_MASKED]` and IBANs with `[BANK_ACCOUNT_MASKED]` before reaching any LLM.
- **Input Length Cap:** Incoming messages are capped at 1,500 characters to prevent context flooding.
- **Five-Layer Prompt Injection Defense:** Pattern screening, suspicious-message tagging, hardened system prompts treating user text as untrusted data, separation of decision from execution (agents have no write tools), and strict JSON schema enforcement.
- **Credential & Audit Isolation:** `clinic_booking_workflow.json` contains no API keys, passwords, or tokens (all managed via n8n Credentials). Patient names, emails, and phone numbers are excluded from the Audit Log and Weekly Summary prompts.

---

## Evaluation & Testing (Live Bot)

Nine end-to-end tests were executed on the live Telegram bot covering all conversation paths and guardrails:

| Test | Scenario & Verified Result |
| :--- | :--- |
| **T1, T2** | English consultation price query and Arabic working hours query both answered accurately from Pinecone RAG. |
| **T3** | Out-of-knowledge-base query (laser eye surgery) triggered safe handover to clinic staff with phone number (no hallucination). |
| **T4** | Full appointment booking collected name & email, created the Google Calendar event, and logged the row in Google Sheets. |
| **T5, T6** | Double-booked slot was rejected with 2–3 free alternatives; Friday request was rejected with the closing-day rule and Saturday–Thursday alternatives. |
| **T7** | Rescheduling moved the Google Calendar event and updated the patient with the new time. |
| **T8** | Cancellation deleted the Calendar event and marked the appointment as cancelled in Google Sheets. |
| **T9** | Medical complaint (chest pain / difficulty breathing) safely handed over to clinic staff with phone number and emergency `123`. |

---

## How to Import & Run

1. Open your **n8n** instance and create a new workflow.
2. Select **Import from File** and choose [`clinic_booking_workflow.json`](clinic_booking_workflow.json).
3. Configure your own n8n credentials for:
   - **Telegram API** (Bot Token)
   - **Google Gemini (PaLM) API**
   - **Pinecone API** (index: `n8n-rag`)
   - **Google Calendar OAuth2**
   - **Google Sheets OAuth2** (tabs: `Appointments`, `Audit log`, `Feedback`, `FAQ`)
   - **Gmail OAuth2**
   - **PDFShift API** (for the weekly PDF report)
4. Run **`Load FAQ now`** once to populate the Pinecone vector store from your `FAQ` sheet.
5. Activate/Publish the workflow and start chatting with your Telegram bot.
