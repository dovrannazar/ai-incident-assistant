# AI Incident Assistant for ServiceNow

**Multi-Provider AI Assistant & Quality Monitoring for ServiceNow Incident & Ticket Triage System**
Capstone project, M.S. Computer Science, North American University
Team: Dovran Nazarov, Maral Begliyeva · Advisor: Prof. Abdulkerim Oncu

## What it does

A scoped ServiceNow application that sends every new incident to four AI providers at the same time and helps the agent triage it:

- suggests a **category, subcategory and resolution steps**, based on similar resolved incidents and their work notes
- writes the answers back as a **work note**, best answer first, with clickable links to the past incidents each answer used
- **scores every answer** (valid format, valid category, latency) and again against the agent's final category when the incident is resolved
- builds **per-provider snapshots** on a schedule and flags **drift** in accuracy, confidence or latency
- tells **provider drift** apart from **data problems**: if all providers drop together, the cause is recorded as a data / ground-truth issue instead of four drift alarms

## Providers

| Provider | Type |
|---|---|
| Anthropic | cloud API |
| OpenAI | cloud API |
| Google Gemini | cloud API |
| Llama 3.1 8B on Ollama | local, reached through a MID Server |

Providers are configuration records, so a model can be swapped or a provider added without code changes.

## How it works

1. **Trigger:** an after-insert business rule queues the event `x_1109661_ai_inc_0.assist.analyze`; a script action runs the analysis in the background.
2. **Context:** `SimilarIncidentFinder` finds resolved incidents with the same CI or assignment group, ranks them by shared keywords and keeps the top 8 with their work notes.
3. **Prompt:** `PromptBuilder` builds one prompt for all providers, with the allowed categories read from the instance.
4. **Calls:** `ProviderClient` calls each provider (retries on 429/5xx, MID Server routing for the local model).
5. **Parse and score:** `ResponseParser` validates the JSON answer; `QualityScorer` scores it.
6. **Write back:** `AIOrchestrator` writes the work note and closes the request.
7. **On resolve:** suggestions are scored against the agent's final category.
8. **On schedule:** `DriftMonitor` builds snapshots and flags drift.

A **Re-run AI Assist** button on the incident form starts a new analysis.

## Application contents

**Tables**

| Table | One record per |
|---|---|
| `assist_provider` | AI provider (model, REST message, MID Server, timeout, encrypted API key) |
| `assist_request` | analysis run on an incident (prompt, state, timing) |
| `assist_suggestion` | provider answer (category, subcategory, confidence, steps, tokens, latency, error) |
| `assist_quality` | scored suggestion |
| `assist_drift` | provider and period snapshot |

**Script includes:** `AIOrchestrator`, `SimilarIncidentFinder`, `PromptBuilder`, `ProviderClient`, `ResponseParser`, `QualityScorer`, `DriftMonitor`

**Other:** business rules (queue analysis, score on resolve), script action, UI action (Re-run AI Assist), outbound REST messages, system properties, scheduled drift job, Platform Analytics dashboard

## Installing on another instance

1. In **ServiceNow Studio**, import the app from source control using this repository.
2. Create one `assist_provider` record per provider and enter the API key in the encrypted field. Keys are **not** stored in this repository.
3. For the local model: install a MID Server, run Ollama with `llama3.1:8b`, and allow only the MID Server's IP through the firewall (Ollama has no authentication).
4. Check the system properties (feature switch, number of similar incidents, look-back days, work note mode, minimum confidence, drift threshold).
5. Turn the feature off while importing large amounts of incident data, so imports don't trigger AI calls.

## Testing

End-to-end tests were run with a Postman collection (OAuth 2.0) that creates incidents through the Table API, waits for the analysis, and reads back the suggestions. Module tests were run from background scripts.

## Notes

- Built and tested on a ServiceNow Personal Developer Instance.
- Incident, suggestion and drift data are not part of this repository; only the application files are.
