---
title: Support — Alertbridge for Jira
---

# Support

**Alertbridge for Jira** is built and supported by **DataForte AB**.

- **Email:** hello@dataforteab.com
- **Docs:** https://dataforteab.github.io/alertbridge/
- **Language:** English
- **Hours:** Swedish business days, 09:00–17:00 CET
- **First response:** within two business days

## Before you write

Most problems fall into one of these:

**No Jira issues are being created.** Check three things in order: your alerting tool posts to the
app's URL using the standard Opsgenie Alert API "create" shape; the alert rule or notification
policy actually fires that webhook; and a rule exists in Alertbridge whose alert tag or priority
matches the alert (for example `team:payments`, `P1`, or `*` to catch every alert).

**A closed alert does not close its Jira issue.** Alertbridge closes an issue when it receives a
*close* event carrying the same alert alias, so confirm your tool sends the close webhook and that
the alias matches the one on the original create event. Because the app makes no outbound calls, it
cannot poll your alerting tool — it relies on the close webhook (the hourly reconcile only
re-processes events it already received).

**Duplicate issues for one alert.** Dedup is keyed on the alert **alias**. If your source sends a
different alias each time, the app cannot tell it is the same alert — set a stable alias on the
alert.

**The Alert panel is missing on an issue.** The panel only appears on issues Alertbridge linked. On
issues created before the panel shipped, the marker property is absent.

**The subscription lapsed.** Issue creation and status sync stop; rules, links and the panel stay.
Renewing resumes everything with no reconfiguration.

When you write, include your Jira site URL, the alert alias and roughly when it happened — that is
usually enough to find it in the logs.

## Links

- [Privacy Policy](privacy.html)
- [Terms of Service](terms.html)
