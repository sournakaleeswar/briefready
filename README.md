# BriefReady — Zero-Hallucination Project Scoping & Audit Engine

**Team:** `kalish_solo` | **Event:** CodeAstra India 2026 (Round 2 Build)

BriefReady converts vague, unstructured client requests (emails, WhatsApp messages, Slack threads, or call notes) into structured, verifiable project briefs without inventing missing facts.

## Core Architecture & Features
- **Two-Stage Extract-and-Verify Firewall:** Separates **Confirmed Requirements**, **Unclear/Subjective Wording**, and **Missing Decisions**. Every confirmed or unclear claim is validated against the original message via strict verbatim substring matching (`source.includes(quote)`), blocking unverified claims.
- **Interactive Split-Screen Source Citation Viewer:** Tapping any extracted card highlights the exact verbatim quote inside the client's original message on the left.
- **Quantitative Scope Ambiguity Risk Score (0–100):** Evaluates commercial, timeline, deliverable, and acceptance risks before work begins.
- **Live-Editable Draft Brief & Deliverables Checklist:** Unstated requirements explicitly default to `"To be confirmed"` rather than being guessed. Users can edit all fields, add/check deliverables, and export full Markdown.
- **Channel-Tailored Client Clarification Generator:** Generates prioritised questions formatted for **WhatsApp/Slack** or **Formal Email** with one-click clipboard copy and print/PDF export.
- **Zero-Key Instant Mode + Optional Live Gemini API Mode:** Works out of the box with a deterministic heuristic verifier, with an optional drawer to plug in a Google Gemini API key guarded by the same verbatim substring firewall.

## Planned Round 3 Enhancements
1. **Client Reply Re-Ingestion & Scope Diff Tracker (`v1` vs `v2`):** Paste follow-up client replies to automatically resolve `"To be confirmed"` fields and highlight scope changes.
2. **Category-Weighted Risk Breakdown & Estimate Guardrails:** Granular risk sub-scores across Timeline, Content Ownership, Platform Choice, and Acceptance Criteria.
3. **Read-Only Client Sign-Off Sheet & Shareable Snapshot:** Generate a clean client approval view to lock scope before project kickoff.
