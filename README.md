# Phishing Simulation and Analysis Lab

A full phishing simulation loop with GoPhish and MailHog, then analysis of the resulting `.eml` with PhishLens.

## Tools

- **GoPhish** — phishing simulation platform
- **MailHog** — local fake SMTP server (nothing leaves the machine)
- **PhishLens** — `.eml` phishing analyzer

## What this shows

- **Red team:** sent a simulated phishing email using urgency, fear, and authority
- **Blue team:** analyzed the resulting `.eml` with PhishLens
- **Documentation:** full write-up of setup, campaign results, and findings

## Findings

- Risk score: **50/100 → SUSPICIOUS**
- PhishLens flagged exactly the levers planted in the template:
  - Link to raw IP address (+20)
  - Pressure/urgency language (+15)
  - Asks for credentials (+15)
- Limitation: MailHog doesn't add SPF/DKIM/DMARC headers, so authentication couldn't be checked

## Real sample analysis

Also includes analysis of a real public phishing sample — **100/100 → LIKELY PHISHING**. See `02-real-sample-analysis.md`.

## Full write-up

See `phishing-simulation-lab.md` for the step-by-step record.
