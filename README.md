# AI Product Newsletter Research Agent

An automated research layer for a weekly **AI Product** newsletter. Every Monday 09:00 it polls **5 sources across 5 categories**, asks **Google Gemini** to extract a structured insight per item, stores them in a queryable Google Sheet, and generates a linked weekly digest.

Built with **n8n** + **Google Gemini** (`gemini-2.0-flash`) + **Google Sheets**.

## Contents

```
.
├── SUBMISSION.pdf                         # Full report — read this first
├── SUBMISSION.md                          # Report source (Markdown)
├── workflow/
│   └── newsletter-research-agent.json     # n8n workflow export — import to run
└── docs/
    └── submission-email.md                # Submission email draft
```

## What it does

1. **Monitors 5 sources** — TechCrunch AI (RSS), TLDR AI (newsletter), arXiv cs.AI (research), Product Hunt (launches), OpenAI Blog.
2. **Collects** the last 7 days, merges, de-dupes by URL, and caps the run (max 8 items) to stay inside the Gemini free tier.
3. **Extracts** a structured insight per item with Gemini — summary, theme, key data points, signal score (1–5).
4. **Stores** each insight as a row in the `Insights` tab of a Google Sheet.
5. **Generates a weekly digest** in Markdown (top themes, key data points, launches, linked sources) into the `Digests` tab.

## Run it

1. Import `workflow/newsletter-research-agent.json` into n8n.
2. Create a Google Sheet with `Insights` and `Digests` tabs (each with a header row) and set its ID in both Google Sheets nodes.
3. Add credentials: **Gemini API** (Header Auth, header `x-goog-api-key`, free key from aistudio.google.com) and **Google Sheets** (OAuth2).
4. Activate — runs every Monday 09:00.

Full setup, sample digest, builder's note, and source attribution are in **[SUBMISSION.pdf](SUBMISSION.pdf)**.
