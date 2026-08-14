---
title: Privacy Policy — Alertbridge for Jira
---

# Privacy Policy

**DataForte AB** · Tant Gröns väg 54, 147 60 Uttran, Sweden
Contact: hello@dataforteab.com
Last updated: 14 August 2026

This policy describes how the Atlassian Marketplace app **Alertbridge for Jira** ("the app")
handles data. The app is built on Atlassian Forge and runs on Atlassian's infrastructure.

## What the app does with your data

Alertbridge connects Opsgenie-compatible on-call alerting to a Jira Cloud site. To do that it
processes:

- **Alert metadata** received from the webhook you configure to post the standard Opsgenie Alert API
  "create" shape: the alert message, alias, priority, tags, entity, details, and the status
  (created / closed).
- **Jira issue data** needed to create and update issues: project key, issue type, issue key and
  the comments the app itself writes.
- **Configuration you enter**: your alert rules.

The app does not collect analytics, does not profile users, and does not sell or share data with
anyone. DataForte AB has no access to your Jira site or your alerting tool.

## Where data is stored

All app data lives in **Forge Key-Value Store**, inside Atlassian's cloud infrastructure, scoped to
your installation. DataForte AB operates no servers and stores no copy of your data.

Stored per installation:

| Data | Purpose |
|---|---|
| Alert rules, keyed by alert tag or priority (e.g. `team:payments`, `P1`, or `*` for all alerts) | deciding which alerts create issues in which Jira projects, with a mute list |
| Link index (alert alias ↔ Jira issue key, timestamps) | deduplicating a repeating alert onto one issue and tracking closure |
| Alert snapshot per linked Jira issue (message, alias, priority, tags, entity) | rendering the Alert panel |

The app stores no credentials, because it makes no outbound calls to any alerting service.

## Data sent outside Atlassian

**Nothing is sent outside Atlassian.** Alertbridge is inbound-only: it receives webhooks in the
Opsgenie Alert API shape and writes to Jira within your own Atlassian tenant. It makes no outbound
calls to Opsgenie or any other external service, and it holds no credentials to do so.

## Personal data

The app does not intentionally process personal data. Two indirect cases are worth naming:

- An alert payload may contain personal data if your own alert messages, entities, details or tags
  put it there. The app copies the message, alias, priority, tags and entity into a Jira issue in
  your own site.
- If a rule sets a default assignee, that Jira user's Atlassian account id is stored in the rule.

DataForte AB acts as a **data processor** for whatever passes through the app; you remain the
**controller**. There are no sub-processors: nothing leaves Atlassian's infrastructure at all.

## Legal basis for processing

Where the GDPR or UK GDPR applies, we process data on two bases: to **perform the contract** under
which the app is provided to you (Art. 6(1)(b)), and the **legitimate interest** (Art. 6(1)(f)) you
and we share in operating the integration you configured — creating, deduplicating and synchronising
issues — which cannot be achieved less intrusively, because the app handles only the data those
functions require. As processor we act on your documented instructions as controller; you determine
the legal basis for the underlying alert and issue data.

## International transfers

Data is stored and processed within your Atlassian Cloud tenant, in the region Atlassian assigns to
it. The app creates no cross-border flow of its own — nothing leaves Atlassian's infrastructure.
Any transfer of personal data outside the EEA is covered by the standard contractual clauses and
safeguards that Atlassian maintains under its own agreement with you; DataForte AB introduces no
additional transfer of its own.

## Retention and deletion

Data lives for as long as the app is installed. **Uninstalling the app deletes its Forge storage**.
Jira issues the app created remain in your Jira site, because they are your issues.

To request information or deletion at any other time, write to hello@dataforteab.com. We answer
within 30 days.

## Your rights

Under the GDPR you may request access to, correction of, or deletion of personal data, and you may
lodge a complaint with the Swedish data protection authority (Integritetsskyddsmyndigheten).

## Security and incident notification

The incoming webhook is a per-installation Forge web trigger reached at an unguessable URL, and
where you add a shared secret to the webhook payload the app checks it before acting. Because the
app stores data only inside your Atlassian tenant and sends nothing out, a breach of that stored
data would be an Atlassian platform event handled under Atlassian's incident process; where we
become aware of an incident affecting data the app processes, we will notify you at the vendor
contact on your installation without undue delay.

## Children

The app is a business tool for software teams. It is not directed to children, and we do not
knowingly process children's data.

## Changes

Material changes to this policy will be published on this page with a new "last updated" date.
