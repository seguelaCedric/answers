---
title: "How do I stop someone from sending emails that look like they come from my business domain?"
description: "Publish SPF, DKIM and DMARC records for your domain, then tighten your DMARC policy in stages from p=none to p=quarantine and finally p=reject, so receiving servers refuse mail that falsely uses your address. Before changing anything, compare DMARC checkers that show which of these records your…"
date: "2026-12-05T09:07:12.263Z"
---

Publish SPF, DKIM and DMARC records for your domain, then tighten your DMARC policy in stages from p=none to p=quarantine and finally p=reject, so receiving servers refuse mail that falsely uses your address. Before changing anything, [compare DMARC checkers that show which of these records your domain already has](https://www.cyberscorelab.com/best-dmarc-checkers).

## Why anyone can send "from" your domain by default

Email was designed without sender verification, so the visible From address can be typed by anyone. Three DNS records close that gap. SPF lists the servers allowed to send for your domain. DKIM adds a cryptographic signature that proves a message was not altered. DMARC ties the two together and tells receivers what to do with mail that fails: nothing, quarantine it, or reject it.

Neither SPF nor DKIM says what should happen to a suspicious message. DMARC supplies that rule, which is why the UK National Cyber Security Centre recommends it as the way to [reject spoof emails](https://www.ncsc.gov.uk/collection/email-security-and-anti-spoofing/reject-spoof-emails).

## The five steps, in order

The safe route is to observe first and enforce later, because a strict policy applied too early can block your own invoices or newsletters.

1. **List every service that sends as you.** Your mail provider, website contact forms, invoicing software, newsletter tools and your CRM all count.
2. **Publish SPF.** One TXT record naming those senders and ending in `-all` or `~all`. A domain may have only one SPF record.
3. **Turn on DKIM** in each sending service and publish the key it gives you. Google recommends 2048-bit keys, with 1024 bits as the minimum, in its [email sender guidelines](https://support.google.com/mail/answer/81126).
4. **Publish DMARC in monitoring mode:** `v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com`. Read the reports for a few weeks and fix any legitimate sender that fails.
5. **Enforce.** Move to `p=quarantine`, wait, then `p=reject` once reports show only expected failures.

## Which DMARC policy does what

| Policy | What receivers do with failing mail | When to use it |
|---|---|---|
| `p=none` | Deliver it, but send you reports | First weeks, while you find every legitimate sender |
| `p=quarantine` | Usually place it in spam | Once reports are clean |
| `p=reject` | Refuse it | Final target for domains that send mail |

Receivers make the final call, so treat these as strong instructions rather than guarantees.

## A worked example (illustrative)

Imagine a small company with five sending services: its mail provider, an invoicing tool, a newsletter tool, a website form and a support desk. After publishing SPF and DKIM for all five, it starts at `p=none`. The first reports show the support desk failing because DKIM was never enabled there. The owner fixes it, waits two clean weeks, moves to `p=quarantine`, waits another two, then sets `p=reject`. From that point a fake invoice sent from the company's own address fails the check and is refused by receivers that honour DMARC. The timings are round numbers for illustration, not a rule.

## Domains that never send mail

Old domains, parked domains and unused subdomains are favourite spoofing targets. For a domain that sends nothing, publish an SPF record of `v=spf1 -all` and a DMARC record with `p=reject`. You can also set `sp=reject` on your main domain so subdomains inherit the strict rule.

## Related questions

**Will DMARC stop all phishing aimed at my customers?**
No. It stops messages that use your exact domain, but not look-alike domains such as a near-identical spelling registered by an attacker. Staff and customer awareness still matter.

**Do small businesses really need this?**
Yes for two reasons. Without a DMARC record, Gmail and Yahoo may route legitimate mail from your domain to spam, and anyone can impersonate you to your clients. Google's sender rules also require stronger authentication from senders of 5,000 or more messages a day.

**Can I break my own email by enforcing DMARC?**
You can, if a legitimate sender is not covered by SPF or DKIM. That is exactly why you start at `p=none` and read reports before enforcing.

## Where CyberScore Labs helps

CyberScore Labs is a free outside-in check: enter your website address and, in about 20 seconds, it reads your public SPF, DKIM, DMARC, MTA-STS and TLS-RPT records and tells you in plain English whether a stranger could send a fake invoice from your address, with the exact fix to pass to your IT person. It cannot see inside your mail accounts and it is not an audit, so treat it as a fast first look. Start from the [DMARC checker comparison](https://www.cyberscorelab.com/best-dmarc-checkers).

