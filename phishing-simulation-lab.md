# Phishing Simulation and Analysis Lab

**Date:** 2026-12-27  
**Environment:** Kali Linux, GoPhish, MailHog, PhishLens

## Goal

Send a simulated phishing email, catch it locally, then analyze the `.eml` — covering both the red-team side (simulation) and the blue-team side (analysis).

## What I Built

- GoPhish running locally as the phishing platform
- MailHog as a fake SMTP server — catches outgoing mail, nothing leaves the machine
- A "password expires today" campaign using urgency, fear, and authority
- PhishLens to analyze the `.eml` that arrived

## Step-by-Step

### 1. GoPhish setup

Installed from Kali's package manager. Started the real binary (`/usr/lib/gophish/gophish`), not `gophish-start` — the wrapper hides the actual admin password.

Hit `no valid version found` on first start. Fix: `cd` into the directory that contains the `db/` folder before running the binary.

### 2. MailHog

Ran as a standalone binary. SMTP on `127.0.0.1:1025`, web UI at `http://localhost:8025`.

GoPhish's Sending Profile points at `127.0.0.1:1025`, no authentication.

### 3. Campaign

- **Template:** "Action Required: Your password expires today" — urgency ("expires today"), fear ("account will be suspended"), authority ("IT Support")
- **Landing page:** simple "this was a phishing simulation" page, password capture disabled
- **Target:** own email (caught by MailHog)
- **Results:** sent → opened → clicked, all recorded in the GoPhish dashboard

### 4. Analysis

Downloaded the `.eml` from MailHog and ran `phishlens analyze ~/phishing-lab/sample.eml`.

Output:

`Risk: 50/100 → SUSPICIOUS`

`+20  [Links] Link to a raw IP address`

`+15  [Content] Pressure or urgency`

`+15  [Content] Asks for credentials or account details`

`note  No authentication results (SPF/DKIM/DMARC not available)`

## Findings

PhishLens flagged exactly what was planted in the template:

| Indicator | Score | Why it showed up |
|---|---|---|
| Link to raw IP address | +20 | GoPhish URL was set to localhost for the lab |
| Pressure/urgency language | +15 | "immediately", "account will be suspended", "expires today" |
| Asks for credentials | +15 | "reset your password" |

**Risk score: 50/100 → SUSPICIOUS.** Not conclusive, but enough warning signs to warrant caution — a fair verdict for a simulated email.

**On authentication:** MailHog doesn't add `Authentication-Results` headers, so SPF/DKIM/DMARC couldn't be checked. In a real SOC, the analyst would check those on the original received message.

## Next

- Analyze a real public `.eml` phishing sample and compare
- Add SPF/DKIM/DMARC by sending through a real mail server
- Add more levers: attachment, shortened URL, look-alike domain
- Write the blue-team response: what a SOC analyst does with this email
