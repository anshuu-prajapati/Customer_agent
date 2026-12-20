# Call agent: architecture, call flow, and build guide

This guide explains how the voice agent in this repository works, how to follow a call from start to finish, and how to build a similar agent from scratch.

## At a glance

The application is an Express webhook server. Twilio connects the phone call and sends speech/keypad input to the server. The server keeps call state, extracts the facts needed to register a JCB service complaint, asks Azure OpenAI to handle conversational turns, turns replies into speech, and submits a confirmed complaint to the service API.

```mermaid
sequenceDiagram
    participant C as Caller
    participant T as Twilio
    participant S as Express server
    participant A as Azure OpenAI
    participant V as Cartesia / Google TTS
    participant B as Service API

    C->>T: Calls the business number
    T->>S: POST /voice (CallSid, From)
    S->>S: Create per-call state; start customer lookups
    S-->>T: TwiML greeting + speech/keypad Gather
    T->>C: Play greeting
    C->>T: Speaks or enters digits
    T->>S: POST /voice/process (SpeechResult or Digits)
    S->>S: Silence/FAQ checks, extract fields, validate state
    S->>A: Context + available function tools
    A-->>S: Reply and/or function call
    S->>S: Execute function; update call state
    S->>V: Generate spoken response
    V-->>S: Audio (with Google voice fallback)
    S-->>T: TwiML containing audio and the next Gather
    T->>C: Speak next question / response
    Note over C,S: Repeat the input → process → respond loop
    C->>T: Confirms the final complaint details
    T->>S: POST /voice/process
    S->>B: POST complaint
    B-->>S: Complaint/job identifier
    S-->>T: Confirmation and hangup TwiML
    T->>C: Confirmation
```

## The active implementation in this repository

The main call path is in [`server.js`](server.js), [`routes/voiceRoutes.js`](routes/voiceRoutes.js), and [`utils/ai.js`](utils/ai.js):

1. `server.js` mounts `voiceRoutes` at `/voice`, so `router.post("/")` is `POST /voice` and `router.post("/process")` is `POST /voice/process`.
2. `POST /voice` receives Twilio's `CallSid` and caller number, creates a call record in the route's `activeCalls` map, starts phone/machine lookups in the background, and returns TwiML that speaks a greeting and gathers speech or keypad input.
3. Twilio posts the result of each Gather to `/voice/process`. The handler uses `Digits` first when present, otherwise `SpeechResult`. It handles silence and FAQ matches, runs fast extraction, maps cities to service branches, validates machine numbers, and handles confirmation/update paths.
4. `getSmartAIResponse()` builds the prompt from the current call state and recent messages. When `USE_FUNCTION_CALLING=true`, the request includes the Phase 1–5 tools defined in `utils/function_definitions.js`. The route executes returned tools through `utils/function_handlers.js`; the handlers update validated call data and support corrections, confirmation, escalation, and complaint submission.
5. The route creates TwiML for the next turn. `speak()` uses Cartesia audio when available, served from `/stream-audio/:audioId`; fallback paths use Google text-to-speech or Twilio's basic `<Say>`.
6. When the caller confirms, `handleSubmit()` calls `submitComplaint()`, which sends the complaint to the external service API, speaks a confirmation, hangs up, and removes the call from memory.

### Files to know

| Purpose | Files |
|---|---|
| HTTP server and Twilio routes | `server.js`, `routes/voiceRoutes.js`, `routes/outbound.js` |
| AI prompt, tools, and execution | `utils/ai.js`, `utils/dynamic_prompt_builder.js`, `utils/function_definitions.js`, `utils/function_handlers.js` |
| Speech extraction and FAQs | `utils/data_extraction.js`, `utils/faq.js` |
| Speech output | `utils/cartesia_tts.js`, `utils/audio_cache.js` |
| Call/service logging | `utils/service_logger.js`, `utils/performance_logger.js`, `utils/clean_debugger.js` |
| Optional knowledge graph | `utils/kg_service.js`, `knowledge_graph/`, `neo4j/` |

There are other implementations and prototypes in the repository. `server.js` imports `routes/voice_simple.js` but does **not** mount it. Likewise, `core/conversation_engine.js` and the `core/` response/slot modules are not used by the active `voiceRoutes.js` call path. When tracing or changing live behavior, start with the mounted route rather than assuming these alternate files are active.

## What a successful complaint call collects

The active route requires:

- A 3–7 digit machine number that has been validated against the service API.
- A complaint title (and any additional complaint details).
- Machine status: `Breakdown` or `Running With Problem`.
- A city that can be mapped to a service city/branch (`city_id`).
- The caller's phone number, normally taken from Twilio's `From` value at submission time.
- A final spoken confirmation before submission.

The caller's name, machine model, and registered phone can be populated from the machine/phone lookup. The city mapping also supplies the branch and coordinates used in the complaint payload.

## Building a call agent from scratch

Build the smallest reliable flow first; add generative behavior only after the call lifecycle is sound.

1. **Define the job and required data.** Write down what the agent is allowed to do, exactly which fields are required, how each field is validated, and what counts as a successful end state. For this use case: identify the machine, understand the problem, locate it, confirm the summary, then register the complaint.
2. **Choose the telephony provider and webhook contract.** Buy/configure a number, point its inbound voice webhook at a public HTTPS endpoint, and learn the provider's request fields and response format. Twilio expects TwiML here. Keep a separate outbound-call endpoint if the application needs to initiate calls.
3. **Implement a deterministic call state.** Key each session by the provider's unique call ID. Store the transcript, extracted values, validation results, pending confirmation, retry counts, and start time. Define explicit states and transitions such as `greeting → collect_machine → validate_machine → collect_problem → confirm → submit → complete`.
4. **Create the listen/respond loop.** Return a prompt inside a speech/keypad `Gather`. On the next webhook, normalize the input, enforce timeouts/retry limits, update state, and return another Gather. Always have a response for silence, unrecognized speech, and a failed dependency.
5. **Extract important fields deterministically.** Use validation and lookup rules for IDs, phone numbers, city names, and enumerated states. Use speech recognition and an LLM to understand natural language, but do not let an LLM decide whether an invalid ID is valid or whether a complaint was actually saved.
6. **Add the conversational model and tools.** Give the model only the current state, recent turns, known facts, and the next allowed actions. Define narrow functions such as `capture_machine_number`, `capture_complaint`, `validate_machine_number`, and `submit_complaint`. Validate tool arguments and re-check business rules in server code before executing side effects.
7. **Add speech output and fallback.** Convert concise replies to audio, then place that audio in the provider's call response. Have a lower-dependency voice fallback for TTS outages. Use short prompts, speak numbers clearly, and allow interruption only if the provider/response flow handles it correctly.
8. **Integrate business APIs last.** Isolate lookups and submission behind service functions with timeouts, explicit success/failure results, and safe retries. Ask the caller to confirm the final details before any irreversible action. Make submission idempotent so a repeated webhook cannot create duplicate complaints.
9. **Test with real call-shaped cases.** Test normal speech, spoken digits, corrections, noise/empty input, a caller interrupting, invalid IDs, unknown cities, API timeouts, duplicate callbacks, and a caller who declines. Review recordings/transcripts and fix the highest-friction prompts first.
10. **Deploy with operational protections.** Use HTTPS, secret storage, request-signature validation for provider webhooks, structured logs with call IDs, latency/error metrics, alerts, and a human handoff route. Persist active sessions outside process memory before running multiple server instances.

## Run and configure this project

The root `package.json` uses Node.js ES modules and provides `npm run dev` and `npm start`. There is no root `.env.example`, so configure the environment through your local ignored `.env` file or deployment secret manager. The active call path references these settings:

| Variable | Purpose |
|---|---|
| `PORT` | Express listening port; defaults to `3000` |
| `PUBLIC_URL` | Public base URL used by Twilio callbacks and generated audio URLs |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | Credentials for creating outbound calls |
| `TWILIO_PHONE_NUMBER` | Caller ID for `/outbound/call` |
| `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT` | Azure OpenAI client credentials/endpoint |
| `AZURE_OPENAI_DEPLOYMENT` | Model deployment; defaults to `gpt-4o-mini` |
| `AZURE_OPENAI_API_VERSION` | API version; defaults to `2024-02-15-preview` |
| `USE_FUNCTION_CALLING` | Set to `true` to enable the tool definitions and handler flow |
| `CARTESIA_API_KEY` | Enables the preferred Cartesia speech-generation path |
| `HUMAN_AGENT_NUMBER` | Optional handoff destination; the current code has a fallback number |

Install and start:

```bash
npm install
npm run dev
```

Expose the server at a public HTTPS URL and configure the Twilio number's voice webhook as `POST <PUBLIC_URL>/voice`. The outbound API is `POST <PUBLIC_URL>/outbound/call` with a JSON body containing `to`. Test calls only with authorized test numbers and accounts. Never put real API keys in this document, source control, or test output.

The root `npm test` command is currently a placeholder that exits with “no test specified”; it is not an automated test suite. The `test-*.js` scripts are manual utilities, so verify their behavior and dependencies before using them against a live service.

## Things to watch before calling this production-ready

- **Per-process session memory:** the active route stores calls in a JavaScript `Map`. A restart loses active sessions, and multiple instances will not share them. Use a shared TTL store (for example Redis) and sticky routing or shared state before scaling.
- **Webhook trust and duplicate requests:** verify Twilio signatures, validate expected fields, and make submission idempotent. Ensure retries of the same callback cannot submit twice.
- **Truthful outcomes:** only tell the caller a complaint was registered after the service API confirms success. Handle API failure explicitly and provide a safe retry or human handoff.
- **Provider and API latency:** keep speech turns short, set bounded timeouts, measure lookup/LLM/TTS/submission latency, and preserve a spoken fallback if one dependency is unavailable.
- **PII and recordings:** phone numbers, names, transcripts, and complaint details are sensitive. Minimize retention, restrict log access, and follow the applicable consent and retention rules.
- **Startup logging:** `routes/outbound.js` currently prints the Twilio account SID and phone number. Remove or mask these logs before production deployment.
- **Configuration drift:** the service API base URL is hard-coded in route/helper files, and some dependencies (such as MongoDB) are not initialized by `server.js`. Confirm which integrations are actually active in the deployment instead of assuming every package or README describes the live path.
- **Knowledge graph:** the repository includes Neo4j data/import scripts and KG helpers, but the complaint flow should remain usable if the optional graph is unavailable. Test the fallback path.

## Making calls go well: a practical checklist

- The first greeting says who the agent is and what it can do.
- Each turn asks one clear question and acknowledges useful information already provided.
- A caller can correct an earlier answer without restarting the call.
- Machine numbers and city/branch assignments are read back when uncertain.
- Silence and low-confidence speech lead to a short repeat or keypad option, not an endless loop.
- The final summary is confirmed before submission; failure is never presented as success.
- A human handoff or clear callback path exists for urgent, repeated, or unsupported requests.
- Call logs show per-turn timings and outcomes without exposing secrets or retaining more personal data than needed.
