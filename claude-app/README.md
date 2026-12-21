# Governance Companion (Claude app, 2026 edition)

`governance-companion.html` is the source for the Claude artifact version of the Governance Companion.
It replaces the v5 finance-leader assessment (repo root, also served in Lovable) with:

- An assessment built on the National AI Centre's Guidance for AI Adoption (AI6, Oct 2025), which replaced the Voluntary AI Safety Standard.
- A profile covering micro businesses to enterprises in any sector, with sector questions (APES, AML/CTF tranche 2, APRA, ASIC, NSW digital work systems, EU AI Act, children's privacy).
- A regulatory map and timeline as at 29 November 2026, with every item linked to its official source (regulator, legislation, standards body or issuing body).
- A downloadable PDF executive report (jsPDF, loaded from cdnjs) with clickable source links.
- Optional "Tailor with Claude" plan via the artifact `sample` capability.
- "Ask the tutor" emails the visitor's question to kaushika@automationplayground.com.au through FormSubmit (formsubmit.co), with a prefilled email (mailto) fallback if the page cannot reach it. FormSubmit sends a one-time activation email to that address before it forwards anything.

Guidance only, not legal advice. Re-check the snapshot (`REGS` and `TIMELINE` arrays) before each release.
