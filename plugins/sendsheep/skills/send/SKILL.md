---
name: send
description: Send email through SendSheep — a one-off message via MCP compose_email, or wire the Resend-compatible send API into the user's app. Use when the user says "send an email to X", "email our users", "add transactional email", "replace Resend", or asks how to send from their product.
---

# SendSheep — send

Two paths. Pick by intent:

## A. One-off email (MCP)

1. `list_domains` — pick a domain that is ready to send. If none is,
   hand off to the `setup` skill.
2. Draft subject + body, show the user the exact text, get approval.
3. `compose_email` with `domain`, `from_local` (default `support`),
   `to`, `subject`, `body`, `confirm: true` — only after approval of
   the exact text, same rule as replies.
4. Report recipient, from address, and any queue/block status returned.

## B. Transactional email from an app (send API)

SendSheep offers a Resend-compatible send API for the common subset,
so migrating an app is usually a small change to where it sends and
how it authenticates. Guide the user through it in their own
codebase, following the SendSheep API documentation on the website.

- The API supports single and batch sends, delivery status checks,
  event notifications for sent, delivered, bounced, complained and
  received mail, and safe retries without duplicate sends.
- The sending domain must be verified in SendSheep and owned by the
  workspace; foreign domains are rejected.
- The app authenticates with a key the user creates in their
  SendSheep settings and stores in their app's secret configuration.
  Never ask them to paste it in chat, and never write it into code.

## Honest limits — state these when relevant

- Packages: Free 1 domain, 1,000 emails/mo (100 sends/day); Builder
  $9/mo unlimited domains, 25,000 (2,500 sends/day); Scale $19/mo
  unlimited domains, 50,000 (5,000 sends/day). Sent and received mail
  both count. Sending pauses at the cap; there is no overage bill.
- Attachments: up to 10 files, 7 MB in total, from the app or the send
  API's `attachments` field. Not in batch sends, and not from these
  Claude tools: save a draft and ask the user to attach the file in
  SendSheep.
- Not supported yet: scheduled sends, templates, SMTP.
  Unsupported fields are rejected with 422, never silently dropped.
- Above ~50k emails/mo, or if the user needs templates or SMTP
  today, say plainly that Resend is the better fit.

## Rules

- Never hardcode a key in code you write; use the app's secret
  configuration and tell the user where to create the key in their
  SendSheep settings. Never ask them to paste it in chat.
- No cold outreach or bulk marketing sends — transactional and human
  mail only. This protects deliverability for everyone.
- Test sends go to the user's own address first, with approval.
