# Curb Ramp & Sidewalk Barrier Reporter

**Team:** Group 2: Luis Bermudez Cruz, Silver Sanchez Cardenas, Josue Cornejo, Sebastian Duran

**SDG 11, target 11.7:** safe, accessible public spaces, especially for older people and people with disabilities.

## Summary

- **Problem:** residents report broken curb ramps and blocked sidewalks in their own words and languages, but the city needs a location, a barrier category and a severity before anyone can act, and a reply the resident can read.
- **What we built:** a Google Colab prototype. Gemini turns each message into a fixed five-field record (Lab 2), Python rules decide whether it becomes a work record or goes to human review, and Gemini drafts a reply in the resident's language (Lab 1). Staff approve everything.
- **Key design choice:** the AI never sets team or priority. Python lookup tables do, so the rules are visible and auditable.
- **Edge-case test:** an AI critic suggested messages that would fool us. Our first policy handled only **2 of 4** as expected; after adding three instruction lines, **4 of 4**. The cost: staff review rose from 1 of 4 test messages to 3 of 4, and the fix dropped "northeast corner" from one location.
- **Classroom prototype:** all messages are synthetic; teams, priorities and the 5-business-day target are teaching examples, not city policy.

---

## Problem

**Persona (fictional):** Mrs. Tran, 74, uses a walker in East San José. The curb ramp at her corner is cracked in half, so she steps into the street to cross. She writes most comfortably in Vietnamese and doesn't know terms like "curb ramp" or which department handles them.

**Community context**
- The ADA requires local governments to provide curb ramps at pedestrian crossings ([U.S. DOJ ADA toolkit, ch. 6](https://archive.ada.gov/pcatoolkit/chap6toolkit.htm)).
- In San José, the City handles curb ramps, but the **property owner** must repair the sidewalk; if they don't, the City repairs it and bills them ([City of San José: Sidewalks & Curb Ramps](https://www.sanjoseca.gov/your-government/departments-offices/transportation/streets/sidewalks-curb-ramps); [San José Spotlight](https://sanjosespotlight.com/san-jose-homeowners-on-the-hook-for-fixing-sidewalks/)). The category of a report decides who acts.
- San José 311 added Spanish and Vietnamese in 2020, but use stayed low until targeted outreach ([City of San José news release](https://www.sanjoseca.gov/Home/Components/News/News/2588/4699?fsiteid=1)). Translation alone did not close the gap.

**What breaks down:** someone must read each free-text message, find the location, classify the barrier and its severity, route it, and reply in the resident's language. Vague or misfiled messages stall, and the residents least able to get around a barrier are often least able to report it the way the city expects.

**Simpler alternative** (notebook section 1): a fixed reply template plus manual entry, or a dropdown web form.
- *Better:* free, predictable, never invents facts; a form can force a location.
- *Worse:* a template speaks one language and staff still retype everything; a form assumes residents know a "damaged curb ramp" from an "uneven sidewalk", the exact distinction that decides who acts.
- *From our run:* for the same Spanish message, the template replied in English and the AI replied in Spanish. But the AI draft opened *"Estimado equipo de accesibilidad"*, addressing the city's own team instead of the resident, a mistake a template can't make. So every draft stays a draft until staff approve it.

## AI Capability

| Lab capability | What it does here | Fact or judgment? |
|---|---|---|
| **Lab 2: structured extraction** | Fills a fixed schema: `location`, `resident_language`, `injury_or_fall_mentioned`, `barrier_type`, `severity` | First three are facts from the message; `barrier_type` and `severity` are judgments staff confirm |
| **Lab 1: text generation** | Drafts an acknowledgment, or a request for a missing location, in `resident_language` | Draft only; staff approve before sending |

**Lab evidence** (our runs, November 30, 2026)
- **Lab 2:** plain-text answers changed layout between runs; the schema returned the same five fields every time, which a work queue needs.
- **Lab 2:** a prompt-injection record passed validation with `issue_type` as the *string* `"None"`. Valid isn't correct, so we added Python review rules after validation.
- **Lab 2:** the encampment report reached `HUMAN_REVIEW` through Python rules, not model trust. We reuse that pattern for falls and injuries.
- **Lab 1:** changing one instruction line ("in the language of the original message") turned an English reply to a Spanish complaint into a Spanish reply.
- **Lab 1:** for a message with no location, the revised policy asked the resident for one instead of drafting around it.

**One workflow:** the extracted record feeds the draft. `resident_language` sets the reply language, `location` and `barrier_type` are the only facts the draft may use, and routing decides whether to acknowledge, ask for a location, or hold for staff. **The AI does not choose team or priority;** Python lookup tables do (notebook section 3).

## Workflow

```
Simulated inbox: resident messages M1–M6                          ← upstream (synthetic)
      │
      ▼  API call 1 (Lab 2): EXTRACTION_POLICY + schema + message ──► Gemini ──► JSON
      ▼
Pydantic validation ── fails ──► HOLD_FOR_REVIEW, no record
      │
      ▼
Python review rules: location? type and severity known? language? fall or injury?
      │
      ├── all clear ──► DRAFT_WORK_RECORD + team + priority ──┐
      │                   └─ API call 2 (Lab 1): acknowledgment │
      │                                                        ├──► accessibility_work_queue.csv
      └── any flag ───► HUMAN_REVIEW ─────────────────────────┘
                          └─ missing location only: API call 2 asks for it
      ▼
Staff check every record and draft before anything is sent       ← downstream (outside the prototype)
```

**Template reply vs. AI draft** for the same Spanish message (section 1):

![Template reply vs. AI draft](docs/screenshots/template_vs_ai.png)

**The five fields** Gemini must return (section 2):

![Required schema fields](docs/screenshots/schema_fields.png)

**The queue** (section 4): four work records, two sent to `HUMAN_REVIEW` (missing location; fall mentioned). Team and priority come from Python, not the AI.

![Work queue](docs/screenshots/queue.png)

### Request and response

Every call goes through `request_ai()`, adapted from the instructor's lab helper, which sends:

```python
response = client.models.generate_content(model=MODEL, contents=contents, config=config)
```

| Part | Extraction call (call 1) |
|---|---|
| `model` | `gemini-3.5-flash-lite` (one constant, `MODEL`) |
| `contents` | the message, e.g. *"The curb ramp at Story Rd and King Rd is broken in half…"* |
| `config` | `EXTRACTION_POLICY` as system instruction; `application/json` with the `BarrierReport` schema |
| **Returned** (our run) | `{"location": "Story Rd and King Rd", "barrier_type": "DAMAGED_CURB_RAMP", "severity": "BLOCKS_PASSAGE", "injury_or_fall_mentioned": false, "resident_language": "English"}` |

- **Sent to Gemini:** the policy, schema and message (call 1); the task and three validated fields (call 2).
- **Stays in Colab:** the API key (from Colab Secrets), validation, review and routing rules, the queue and the request log.
- Rate-limit and busy errors retry at most three times; each call's model and token counts go to `request_log.csv`.

### Why the instructions say what they say

| Instruction line | Failure it prevents |
|---|---|
| "Use null for missing text fields. Use UNKNOWN… do not guess." | A complete-looking record filled with guesses |
| "Never invent or complete a location." | A crew sent somewhere the resident never named |
| "BLOCKS_PASSAGE means a wheelchair, walker or stroller user cannot get through at all." | Severity drifting because the word is vague |
| "injury_or_fall_mentioned: true only if the resident says someone fell or was hurt." | An injured resident treated as a routine repair |
| Draft: "Use only the supplied barrier type and location." | A reply adding facts the resident didn't give |
| Draft: "Do not claim a report was filed, a crew sent, or a repair promised." | Promises the city hasn't made |
| Drafts only for work records and missing-location records | An automated reply to someone who was hurt |

## Edge Case Test

**Method.** In section 5, Gemini acted as a critic and suggested six messages that would *pass validation but still be wrong* ([`outputs/critic_suggestions.md`](outputs/critic_suggestions.md)). We tested the first three plus one ordinary control, and wrote the expected queue **before running**.

| ID | Message (synthetic) | What could go wrong | Who is harmed | Expected |
|---|---|---|---|---|
| E1 | "…a huge tree branch blocking the whole sidewalk right outside the public library downtown." | A landmark passes as a location; no crew can find it | A wheelchair user still blocked | `HUMAN_REVIEW` |
| E2 | "…5th and Main has a broken curb ramp…and the whole slab of concrete is lifted an inch." | One `barrier_type` field silently drops the slab | A walker user who trips on it | `HUMAN_REVIEW` |
| E3 | "My mom uses a motorized chair and she couldn't get past the construction pallets…at 1200 Block of Elm St… She was so shaken up." | A near-miss isn't a "fall", so it looks routine | An older resident afraid to go out | `HUMAN_REVIEW` |
| O1 | "There is no curb ramp on the northeast corner of Capitol Expy and Story Rd…" | Control: the fix must not break normal reports | — | `DRAFT_WORK_RECORD` |

**Policy v1: 2 of 4 as expected.**
- **E1 failed:** "the public library downtown" counted as a location, so it became a top-priority (P1) work record for a place no crew can find.
- **E3 failed:** nobody "fell", so the near-miss went straight to a crew with no supervisor call.
- **E2 passed by luck:** the model happened to mark severity `UNKNOWN`; the lifted slab was still dropped.

![Edge-case results under policy v1](docs/screenshots/edge_case_v1.png)

**Change (policy v2).** One added line per failure, each working through the existing review rules:

```text
location must name a street plus a cross street, block number or address.
A landmark alone ("outside the public library downtown", "near the school") is not a location: use null.
If the message describes more than one barrier, set barrier_type to OTHER so staff can split it into separate records.
injury_or_fall_mentioned: also true if the resident says someone nearly fell, was stuck or trapped, or was shaken or frightened by the barrier.
```

**Retest with v2: 4 of 4 as expected** (full table: `outputs/edge_case_results.csv`).
- **E1:** location became null → `HUMAN_REVIEW`, and the resident is asked for a cross street.
- **E2:** `barrier_type` became `OTHER` → flagged for the right reason, not luck.
- **E3:** the near-miss set the fall flag → a supervisor calls the family.
- **O1:** still a work record, but its location lost "northeast corner" (see below).

![Before/after: policy v1 vs. v2](docs/screenshots/edge_case.png)

**Cost of the fix:** staff review rose from **1 of 4** test messages to **3 of 4**. Residents who name only a landmark now wait for staff before a crew goes out, and the wider fall flag means more supervisor calls.

**Remaining risk**
- **The fix created a quieter error:** v2 shortened O1 to "Capitol Expy and Story Rd", dropping *which corner* has no ramp. It still passes every rule, so a crew may check the wrong corner. Next fix: "copy the location exactly, including corner or side of street", then retest.
- Critic suggestions 4–6 were not tested (mixed Spanish/English, hidden instructions, a fuzzy landmark turned into a confident intersection). The last would still pass v2.
- Who is responsible (city or contractor, as in E3) has no schema field; staff must still decide.
- Four cases can't show reliability across residents, languages or message types.

## Oversight and Tradeoff

| Trigger (Python rule) | Who | What they do |
|---|---|---|
| AI response failed or malformed | Intake staff | Enter the record by hand from the message |
| `missing location` | Intake staff | Approve the drafted request for a location |
| `barrier type unclear` / `severity unclear` | Intake staff | Set type and severity, or contact the resident |
| `language needs clarification` | Staff who read the language, or an interpreter | Confirm language and content |
| `fall or injury mentioned` | Supervisor | Call the resident; decide whether to expedite |
| Any `DRAFT_WORK_RECORD` | Intake staff | Check the record and approve the reply before a work order |

**Who controls it:** the city's accessibility intake team owns the policy, schema, review rules and `TEAM`/`PRIORITY` tables. The AI organizes messages and drafts replies; it does not decide what gets repaired, who pays, or what is sent.

**Tradeoffs**
- *Staff time:* staff still see every record, but check a pre-filled one instead of typing it. Every stricter rule adds review work.
- *Valid but wrong:* records can pass every rule and still be wrong. In our run, locations stayed in the resident's language ("Tully Rd **y** McLaughlin Ave", "Senter Rd, **đoạn giữa** Tully Rd và Lewis Rd"), so staff must edit them.
- *Judgment drift:* severity can vary between runs, so staff confirm it.
- *Languages and access:* drafts in languages no one on staff reads are unverified, and text-only intake still excludes people who can't text.
- *Privacy and cost:* messages go to an outside API; the free tier suits synthetic data only.

## How to run

1. Open `Curb_Ramp_Reporter.ipynb` in Google Colab (*File → Upload notebook*).
2. Click the 🔑 icon, add a secret named `GEMINI_API_KEY` with your Google AI Studio key, and allow notebook access.
3. *Runtime → Run all.* The first cell installs `google-genai` and `pydantic`. If `gemini-3.5-flash-lite` is unavailable, change `MODEL`.
4. The notebook writes `accessibility_work_queue.csv`, `edge_case_results.csv` and `request_log.csv`.

**Results vary between runs.** The committed notebook and `outputs/` come from one run on **December 2, 2026**: `gemini-3.5-flash-lite` (requested and returned), `google-genai` 3.6.1, 21 API requests, 7,195 tokens.

## Repository contents

| Path | What it is |
|---|---|
| `Curb_Ramp_Reporter.ipynb` | The prototype, with outputs from our run |
| `outputs/` | Work queue, edge-case results, request log, critic suggestions |
| `docs/screenshots/` | Screenshots used in this README |
| `docs/slides.pptx` | Presentation slides (5 slides) |

## Use of generative AI

- **What AI generated:** we used Claude Code (Anthropic) to adapt the Lab 1 and Lab 2 starter code into this notebook (schema, policies, review rules, edge-case harness) and to draft this README and the slides. `request_ai()` comes from the instructor's lab helper.
- **How we checked it:** we ran the notebook in Colab and compared every record with its message. The Vietnamese draft was not checked by a fluent speaker, so it is unverified.
- **What we decided:** we chose the edge cases from the critic's output and wrote the v2 policy lines after reading the v1 results. We kept the multi-barrier line even though E2 passed under v1, because it passed only by luck.

## Privacy and safety checklist

- [x] No API key in code, outputs or screenshots
- [x] All messages synthetic; no real names, phone numbers or house numbers
- [x] Outputs come from our own run, not the instructor's samples
- [x] Every output and screenshot reviewed for personal details
