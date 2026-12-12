# BriefReady — Zero-Hallucination Project Scoping & Audit Engine

**Team:** `kalish_solo` | **Event:** CodeAstra India 2026 (Round 3 Finale Build)  
**Live App:** https://briefready-lyart.vercel.app

BriefReady converts vague, unstructured client requests (emails, WhatsApp messages, Slack threads, or call notes) into structured, verifiable project briefs without inventing missing facts.

## Round 3 Finale Upgrades

1. **Client Reply Re-Ingestion & Scope Diff Tracker (`v1 → v2`):**
   - Paste follow-up client replies to automatically resolve `"To be confirmed"` fields, recalculate the Scope Risk Score, highlight `v1 → v2` field upgrades, and flag newly introduced scope creep with verbatim quotes.
2. **Category-Weighted Risk Breakdown & Protective Estimate Guardrails:**
   - Breaks down risk across **Commercial & Budget**, **Timeline & Delivery**, **Technical & Infra**, and **Scope & Sign-Off** exposure, and automatically generates protective scope clauses.
3. **LocalStorage Brief Workspace & Read-Only Client Sign-Off View:**
   - Automatically saves active sessions locally, lets users save, load, and delete named brief snapshots, and provides a read-only **Client Sign-Off View** for final approval and print/PDF export.

## Core Architecture & Features

- **Two-Stage Extract-and-Verify Firewall:** Separates **Confirmed Requirements**, **Unclear/Subjective Wording**, and **Missing Decisions**. Every confirmed or unclear claim is validated against the original message via strict verbatim substring matching (`source.includes(quote)`), blocking unverified claims.
- **Interactive Split-Screen Source Citation Viewer:** Tapping any extracted card highlights the exact verbatim quote inside the client's original message on the left.
- **Quantitative Scope Ambiguity Risk Score (0–100):** Evaluates commercial, timeline, deliverable, and acceptance risks before work begins.
- **Live-Editable Draft Brief & Deliverables Checklist:** Unstated requirements explicitly default to `"To be confirmed"` rather than being guessed. Users can edit all fields, add/check deliverables, and export full Markdown.
- **Channel-Tailored Client Clarification Generator:** Generates prioritised questions formatted for **WhatsApp/Slack** or **Formal Email** with one-click clipboard copy and print/PDF export.
- **Zero-Key Instant Mode + Optional Live Gemini API Mode:** Works out of the box with a deterministic heuristic verifier, with an optional drawer to plug in a Google Gemini API key guarded by the same verbatim substring firewall.
