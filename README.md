# MindClarify AI — Pattern Clarification & Doctor Prep

MindClarify AI is a capstone prototype for non-clinical distress pattern reflection, follow-up clarification, deterministic safety triage, and doctor/counselor appointment-prep summaries.

> **Disclaimer:** Informational self-reflection and appointment-prep aid only — **not a medical diagnosis or clinical care**. Entries stay in active session memory only and are not stored in a database.

## Crisis Support (Sri Lanka — 24/7)
If you or someone else feels unsafe or in crisis, reach out immediately:
- **CCCline:** `1333` (24/7, toll-free)
- **National Mental Health Helpline:** `1926` (24/7 Call / SMS / WhatsApp)
- **Sumithrayo:** `0707 308 308` / `0767 520 620` / `011 268 2535`

## Pipeline Overview
- **Zero-shot classifier:** `valhalla/distilbart-mnli-12-3` across four reflection categories:
  - *Situational Stress*
  - *Rumination and Overthinking*
  - *Anxiety-like Worry*
  - *Persistent Low Mood and Burnout*
- **Safety guardrail:** Deterministic crisis-keyword check that bypasses pattern scoring and follow-up prompts.
- **Clarification loop:** Flags close top-two matches (gap `< 15%`) for follow-up context before finalizing prep notes.
- **Interactive UI:** Gradio Blocks app with session reset (`Clear & Wipe Session`) and explicit crisis/status handling.

## Evaluation Summary
- **v2 (24-case evaluation):** `95.83%` top-1 accuracy (23/24)
- **Guardrail & agent checks:** `2/2` (`100.0%`) safety guardrail recall, two-pass follow-up resolution, and `.txt` export verification
- **Legacy v1 (16-case evaluation):** `93.75%` top-1 accuracy (15/16) — retained for reference alongside `mindclarify_confusion_matrix.png`

## Running in Google Colab
1. Open the notebook in Google Colab and run cells in order (or **Runtime > Run all**). First model load may take a minute.
2. Any `*.gradio.live` share link printed by `demo.launch(share=True, ...)` is temporary and expires; launch the UI inside Colab for testing.

## Repository Notes
- Reference, legacy, and draft cells remain in the notebook for auditability (`run_mindclarify_check_legacy`, commented v2 Gradio draft, 16-case legacy eval, and `run_mindclarify_rules_v2`), while the final Gradio cell serves the active UI.
- If GitHub displays the `.ipynb` as raw JSON on mobile or after a large upload, refresh once or open it directly in Colab.
