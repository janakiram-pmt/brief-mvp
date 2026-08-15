# Brief — the psychiatrist's AI intake analyst

> **Expand your service with an AI intern that generates case briefs for you.**

**Brief** is a voice-first AI intake agent for solo and small psychiatry practices. It answers the practice's phone, conducts first-contact intake with new patients, and hands the psychiatrist a structured, ready-to-open **case brief** — so the doctor's scarce time starts at the clinical formulation, not the paperwork. Existing patients are routed straight to the human.

Built as an MVP on **n8n** (the orchestration "brain"), with the live voice/speech layer plugged in on top.

---

## 1. Customers

| | |
|---|---|
| **Beachhead** | Solo & small independent psychiatry practices in **India** |
| **Buyer** | The psychiatrist / practice owner — pays directly (out-of-pocket private market, no reimbursement dependency) |
| **Expansion** | Multi-clinician clinics and teleconsult platforms → then EU solo/independent psychiatry (Germany, France) as a higher-value phase 2 |

---

## 2. Pain points

- **Unpaid intake.** 30–60 min of unbilled discovery per new patient — history, timeline, medications, risk screening — that the doctor does for free.
- **Scarcity of clinician time.** In India there are ~0.75 psychiatrists per 100,000 people; the doctor's hour is the bottleneck, and intake wastes it.
- **Shame-gated demand.** For mental health, the barrier to first contact is emotional, not financial. A low-friction voice line lets a hesitant patient start at their own pace.
- **Admin drag.** Scheduling, triage, tire-kickers, and no-shows eat into billable capacity.

**Net:** the most expensive, scarcest resource in the practice spends its time on work an assistant could do.

---

## 3. North-star flow

```
Patient finds the practice on Google Maps
   → calls the number
   → Brief (voice AI, Tamil / English) answers
        • New patient  → conducts full structured intake
        • Existing     → routed to the human
   → drafts a psychiatry-specific case brief
   → delivers it to the psychiatrist before the appointment
   → psychiatrist reviews → books / declines / sets follow-up guidelines
```

The wedge: a **voice-native, clinician-owned, pre-visit** brief — not a consumer wellness chatbot and not an in-visit scribe.

---

## 4. MVP flow (what this repo builds)

Narrowed to the highest-signal slice: **one specialty** (psychiatry), **one language** (English for the demo; Tamil is the India go-to-market layer), **one channel**. The realtime voice layer is stubbed as external; n8n is the intake brain.

```
Voice platform runs the live call  ──POST transcript──▶  n8n "intake brain"
                                                            │
             ┌──────────────────────────────────────────────┘
             ▼
   RAG-ground against the practice's own protocols
             ▼
   Draft psychiatry-specific case brief
             ▼
   Email brief to the psychiatrist  ──▶  acknowledge to the voice platform
```

---

## 5. n8n technical design

One workflow, two branches (see `brief-workflow.json`; screenshot in §10).

**Branch A — Index the practice's documents (run once)**
`Manual trigger → Google Drive (list + download PDFs) → Data Loader → Recursive Character Text Splitter → Gemini Embeddings → In-Memory Vector Index`
Indexes the psychiatrist's own intake protocols, screening criteria, and guidelines.

**Branch B — The intake brain (called at runtime)**
`Webhook (transcript in) → "Draft Case Brief" agent [Gemini chat model + RAG knowledge-base tool] → Gmail (brief to doctor) → Respond to webhook`

| Choice | Rationale |
|---|---|
| **Webhook** front door | The voice platform calls n8n; clean seam between realtime voice and orchestration |
| **RAG** grounding | Brief reflects *this* practice's protocols, not generic advice |
| Same embedding model index + query | Retrieval consistency |
| Recursive splitter, 1000/200 chunks | Sensible chunk boundaries with overlap |
| System-prompt guardrail | "You do not diagnose or treat — you organize the case"; risk flags surfaced first |

---

## 6. Key technical considerations & trade-offs

Framed honestly as **MVP choice → production path**. These are the gaps that separate a demo from healthcare-grade software.

| Area | MVP choice | Production path |
|---|---|---|
| **Voice / speech layer** | External, stubbed — n8n is not a realtime audio runtime | Vapi / Retell / Twilio for the call; **Sarvam AI / Google / ElevenLabs** for Tamil + English STT/TTS. They call the n8n webhook and speak its response. |
| **Vector store** | In-memory — lives in n8n, zero infra | In-memory does **not** survive restarts or share state across queue workers → move to persistent **PGVector / Qdrant / Supabase** |
| **PHI / data governance** | Transcript → LLM → Gmail (demo only) | Mental-health transcripts are the most sensitive data class: zero-retention/BAA model terms, encryption, retention limits, consent capture at call start, **no Gmail as a PHI channel**, and no PHI in n8n execution logs |
| **Crisis handling** | A prompt instruction ("surface risk") | A prompt is not a mechanism, and email is not an escalation path. Needs a **deterministic risk classifier + synchronous escalation** (in-call hotline hand-off, immediate SMS/call to on-call clinician) |
| **Webhook robustness** | Open endpoint, single pass | Signature/token **auth**, an **idempotency key** (voice platforms retry POSTs → duplicate briefs), and an **error workflow** with retry + dead-letter + alert |
| **Model** | `gemini-2.5-flash` (brief) + `gemini-embedding-001` (index/query), on Google AI Studio's **free tier** — a low-volume MVP runs at ≈ zero cost | Paid/enterprise tier with **no-training data terms** (the free tier may use data to improve products — unfit for real PHI); clinical eval + output guardrails; **pin the embedding dimension** before moving to a persistent store, since `gemini-embedding-001` defaults to 3072 dims (configurable to 1536/768) |

---

## 7. Risks

**Regulatory**
- **EU:** software that informs a clinical decision (intake/triage/brief) is very likely a **medical device — MDR Rule 11 → Class IIa**, needing Notified-Body CE marking; it is also **high-risk under the EU AI Act**, on top of **GDPR Art. 9** special-category data. A 12–24+ month, six-figure path before selling at scale.
- **India:** **DPDP Act 2023** is consent-based and lighter (no separate sensitive-data tier, enforcement phasing to ~2027); the **Telemedicine (2020)** and **Telepsychiatry (2020)** guidelines already permit remote intake/prescribing. Lower near-term bar, but evolving.

**Clinical safety & liability** — hallucination in a clinical brief, or a missed risk signal. Mitigations: doctor is always **human-in-the-loop before any action**, no diagnosis, conservative framing, and a real escalation mechanism (see §6).

**Dependency on transcript accuracy** — weak STT (accents, Tamil) produces a weak brief. Garbage-in, garbage-out.

**Adoption & trust** — clinicians are wary of AI. Brief must behave like a reliable *intern* (organizes, defers, flags) — never a replacement making calls.

---

## 8. Market research — India vs EU

**India — the beachhead**
- **Acute demand:** ~0.75 psychiatrists per 100k (~9,000 nationally vs an estimated need of ~36,000). A first-contact intake agent directly attacks the time shortage.
- **Direct buyer:** care is heavily private / out-of-pocket → practices buy tools directly, short sales cycle.
- **Lighter near-term regulation:** DPDP Act 2023 + telepsychiatry guidelines; no device-approval gate to start.

**EU — higher value, slower (phase 2)**
- *Correcting a common assumption:* solo psychiatry is **not** rare in the EU. In **Germany**, the solo "Einzelpraxis" is the single largest model (~52% of SHI outpatient physicians still solo; >6,600 office-based neuro/psychiatry specialists; ~24k psychiatrists). **France** has ~15,500–16,200 psychiatrists with a large "libéral" (private) segment tracked by the national insurer.
- *But the gate is heavy:* MDR Class IIa CE + EU AI Act high-risk + GDPR Art. 9. Germany's **DiGA** reimbursement rail is a real tailwind — but requires the CE mark first.

**Verdict:** **Launch the MVP in India** (0–12 months to real clinical use + revenue); treat the **EU as phase 2** — design for it now (GDPR/ISO-13485 hygiene from day one), and de-risk entry by first shipping a **non-diagnostic "administrative documentation"** tool (lower MDR risk), then upgrading to reimbursable Class IIa / DiGA once funded with clinical evidence.

*Figures are from secondary sources; verify primary KBV / Ameli / WHO tables before a formal deck.*

---

## 9. Competitive research — India + EU

**The gap.** The market has crowded into two buckets that both sit *at or after* the visit: **in-visit ambient scribes** (Nabla, Abridge, Suki, Nuance DAX, Tandem, Heidi; India's Augnito, Eka Care, DocSays) and **general-medicine symptom-triage** engines (Infermedica, Ada, eSanjeevani, Corti's triage agent). **Almost no one occupies the exact slot: a voice AI that talks to the patient at *first contact* and hands the psychiatrist a *psychiatry-specific pre-visit case brief*.**

**India**

| Player | What | Overlap |
|---|---|---|
| **Wysa** (Gateway) | Conversational-AI intake/triage + risk flags | **Partial — closest.** But a consumer chatbot routing to care for payers/employers, not a clinician-facing brief |
| Amaha / Lissun / Kaha Mind / MindPeers | Consumer & EAP therapy platforms | No |
| Augnito / Eka Care / DocSays | AI medical scribes (in-visit) | No |
| eSanjeevani (govt) | National telemedicine + general symptom triage | Partial |
| Sarvam AI | Multilingual voice-AI platform (22 languages) | Partial — an **enabler** to build on, not a competitor |

**EU**

| Player | Type | First-contact intake? |
|---|---|---|
| Tandem / Nabla / Heidi / Nuance DAX / Abridge / Suki | In-visit ambient scribes | No |
| **Corti** | Triage agent + pre-charting, sold as components | Partial |
| **Infermedica** | First-contact intake/triage engine (Class I) | **Yes — closest.** But general-medicine, form-based, outputs a triage recommendation |
| **Ada Health** | First-contact symptom assessment | Yes, but general-medicine triage |

**Closest competitor & how we differentiate**
- **India = Wysa.** Position Brief as *"the psychiatrist's intake analyst"* (voice-native, clinician-owned, physician-grade brief for a solo doctor) vs *"the patient's wellness companion"* (text, routing consumers for enterprise buyers).
- **EU = Infermedica** (Ada/Corti close). Differentiate on three axes none of them combine: **(1) pre-visit / first-contact** (vs scribes' in-visit slot), **(2) psychiatry-specific formulation** (vs general triage routing), **(3) voice-native → doctor-ready brief** (vs symptom-checker forms or care-routing chatbots).

---

## 10. The build

n8n workflow: [`brief-workflow.json`](./brief-workflow.json)

**To view / screenshot:** open n8n → **Import from File** → `brief-workflow.json` → **Tidy up** → screenshot the canvas (sticky notes label each branch). For the raw JSON, select-all → copy → paste into an editor with syntax highlighting.

<img width="512" height="606" alt="Screenshot 2026-08-15 at 15 54 55" src="https://github.com/user-attachments/assets/850fa8a1-92f5-4c1d-9658-3419fc8eeba0" />

---

*Sources (market & competitive): KBV, Statista, Ameli/CNAM, WHO, PIB India, DPDP Act 2023, MoHFW Telemedicine & IPS/NIMHANS Telepsychiatry Guidelines; EU AI Act & MDCG 2019-11; company sites for Wysa, Nabla, Corti, Tandem Health, Heidi, Infermedica, Ada, Augnito, Eka Care, Sarvam AI. Figures indicative — verify primary tables before formal use.*
