# Phishing Email Analysis — Microsoft 365 Credential Harvest Sample

**Date:** 2026-12-27  
**Environment:** Kali Linux, PhishLens  
**Sample:** `01_m365_credential_harvest.eml` (PhishLens public sample — synthetic/redacted)

## Goal

Analyze a real-world-style phishing `.eml` and document the indicators PhishLens flags — the blue-team side of phishing assessment.

## The Email

- **Subject:** "Action required: your mailbox storage is full"
- **From:** `Microsoft 365 <no-reply@micr0soft-365.com>`
- **Authentication:** SPF=fail, DKIM=none, DMARC=fail

## Analysis

Run: `phishlens analyze samples/01_m365_credential_harvest.eml`

**Result: 100/100 → LIKELY PHISHING**

| Score | Indicator | What it means |
|---|---|---|
| +35 | Look-alike sender domain | `micr0soft-365.com` adds words to "microsoft" but isn't a real Microsoft domain — note the zero in `micr0soft` |
| +30 | DMARC failed | The sender's domain did not authenticate the message. Strongest single sign the From address is spoofed |
| +30 | Look-alike link domain | `outlook-office365.mailbox-quota-micr0soft.com` adds words to the brand name but isn't a real Microsoft domain |
| +25 | Link text hides the real destination | Link says `https://outlook.office365.com/storage` but actually goes to the look-alike domain |
| +15 | SPF failed | The sending server is not authorized to send mail for this domain |
| +15 | Asks for credentials | "verify your account", "mailbox storage" — legitimate services rarely ask by email |
| +8 | Pressure/urgency | "within 24 hours" |

## Why this differs from the GoPhish simulation

| | GoPhish simulation | Real sample |
|---|---|---|
| Risk score | 50/100 (SUSPICIOUS) | **100/100 (LIKELY PHISHING)** |
| Authentication | Not available (MailHog doesn't add headers) | **SPF=fail, DKIM=none, DMARC=fail** |
| Sender domain | `lab.local` (fake) | `micr0soft-365.com` (look-alike) |
| Link | `127.0.0.1` (localhost) | Look-alike domain hiding behind legitimate link text |

The simulation taught the workflow. This sample shows what a **real** phishing email's indicators look like — and why authentication results (SPF/DKIM/DMARC) are the strongest signal.

## What a SOC analyst would do next

- Block the sender domain and the link domain
- Check whether anyone in the organization received this email and clicked
- Check for sign-in attempts from the phishing page
- Report the domain to the registrar / email gateway blocklist

## What I'd Do Next

- Analyze a second sample with a different attack type (QR code, attachment-based, or business email compromise)
- Compare PhishLens findings against manual header analysis
- Test what a "benign" email scores to understand the false-positive side
