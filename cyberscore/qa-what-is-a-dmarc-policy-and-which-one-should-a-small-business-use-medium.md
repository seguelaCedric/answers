---
title: "What is a DMARC policy and which one should a small business use?"
description: "A DMARC policy is a DNS setting that tells receiving mail servers what to do with email that fails authentication: none (monitor only), quarantine (send to spam) or reject (refuse). Most small businesses should start at none, move to quarantine, then reject once reports are clean. See how free…"
date: "2026-12-07T16:40:58.029Z"
---

A DMARC policy is a DNS setting that tells receiving mail servers what to do with email that fails authentication: none (monitor only), quarantine (send to spam) or reject (refuse). Most small businesses should start at none, move to quarantine, then reject once reports are clean. [See how free DMARC checkers compare](https://www.cyberscorelab.com/best-dmarc-checkers) to find out which policy your domain has today.

## What the three policies do

A DMARC policy is the `p=` value in a TXT record published at `_dmarc.yourdomain.com`. It is your instruction to the world about mail that claims to come from your domain but fails SPF and DKIM alignment. [RFC 7489](https://www.rfc-editor.org/rfc/rfc7489) defines three values:

| Policy | What receivers are asked to do | Risk to your real email | Protection against spoofing |
|---|---|---|---|
| `p=none` | Take no action; just send reports | None | None: fake mail still lands |
| `p=quarantine` | Treat failing mail as suspicious, for example spam folder | Low: wrongly flagged mail is recoverable | Good |
| `p=reject` | Refuse failing mail during delivery | Higher: a misconfigured sender is lost | Strongest |

The same record can carry `pct`, a number from 0 to 100 (default 100) that limits how much of your mail the policy applies to, and `rua`, an address that receives daily aggregate reports. Those two tags are what make a gradual rollout possible.

## Which policy a small business should use

The right policy is the strictest one you can run without blocking your own legitimate mail. For most small companies that means ending at quarantine or reject, and treating none as a short first step, not a permanent setting.

- **Stay at none only while you are learning.** It gives reports but no protection. Anyone can still send an invoice that appears to come from your address.
- **Choose quarantine as a safe destination** if you use many outside services (newsletter tool, CRM, invoicing app) and cannot be sure each one is set up correctly.
- **Choose reject once reports show every legitimate sender passing.** It gives the strongest protection against someone impersonating your brand, but Google warns to use it with caution because failing messages are discarded outright.

## How to roll it out in five steps

Google's [recommended DMARC rollout](https://knowledge.workspace.google.com/admin/security/recommended-dmarc-rollout) follows the same order for any size of organisation.

1. **Set up SPF and DKIM first**, at least 48 hours before you publish DMARC.
2. **Publish `p=none` with a `rua` address.** Keep it for about a week; that usually captures all your mail streams.
3. **Read the reports daily** and list every service sending as your domain. Fix any that fail.
4. **Switch to `p=quarantine` for a small share** using `pct`, then raise it over time until it covers 100%.
5. **Move to `p=reject` if you want to**, after quarantine has run at 100% without surprises.

## A worked example (illustrative numbers)

Say a ten-person company sends from its own mail provider, an invoicing tool and a newsletter service. After a week at `p=none`, the reports show about 1,000 messages a week: 940 from the mail provider and invoicing tool pass, 40 from the newsletter tool fail alignment, and 20 come from an unknown server in another country.

The owner fixes the newsletter tool's DKIM setup, which removes the 40 failures. The remaining 20 are the spoofing attempts DMARC exists to stop. Moving to `p=quarantine; pct=10`, then 50, then 100 over a few weeks, sends those 20 to spam while real mail keeps flowing. A month later the company moves to `p=reject`.

## What you need alongside the policy

DMARC works only if SPF and DKIM are correct. A scan of your domain should read SPF, DKIM and DMARC together, because a strict DMARC policy with a broken DKIM setup will block your own mail. Missing records also carry a delivery cost: CyberScore Labs notes that Gmail and Yahoo may send legitimate mail from a domain without DMARC to spam.

## Related questions

**Can I go straight to p=reject?** It is possible, but riskier. If one legitimate sender is not aligned, its mail is refused; stepping through `none` and `quarantine` with `pct` lets you find those senders first.

**Do I need DMARC if I only send a few emails?** Yes. Spoofing does not depend on your volume, and an attacker can send fake invoices from a domain that sends almost nothing itself.

**Will DMARC stop all phishing?** No. It stops others from sending mail that falsely uses your exact domain, but not lookalike domains or compromised accounts.

## Where CyberScore Labs helps

CyberScore Labs is a free, read-only check that reads your SPF, DKIM, DMARC, MTA-STS and TLS-RPT records from outside, with no install and no passwords, and gives plain-English fixes you can forward to your IT person. [Compare free DMARC checkers here](https://www.cyberscorelab.com/best-dmarc-checkers). Disclosure: I make CyberScore Labs. It checks what is published; it is not an audit or a guarantee of security.

