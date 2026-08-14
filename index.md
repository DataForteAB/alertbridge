---
title: Alertbridge for Jira
---

# Alertbridge for Jira

On-call alerts become tracked Jira work — created automatically, deduplicated on repeats, and closed
when the alert clears. Built for teams migrating off Opsgenie, using the standard Opsgenie Alert API
shape.

An Atlassian Forge app by **DataForte AB**, available on the Atlassian Marketplace.

## What it does

- An Opsgenie-compatible alert (standard Opsgenie Alert API "create" shape) creates a Jira issue
  carrying the alert message, alias, priority, tags, entity and details.
- The same alert firing again deduplicates onto the existing issue with a single comment instead of
  filling your backlog with duplicates; a repeat alert reopens a closed issue.
- When the alert clears, the linked Jira issue is closed and a note is posted back on it.
- Rules keyed by an alert tag or priority decide the target Jira project, issue type and mute list.
- A conditional Alert panel on each linked issue shows the current alert details.
- An hourly reconciliation scan picks up anything a dropped webhook would have lost.

## Pages

- [Support](support.html)
- [Privacy Policy](privacy.html)
- [Terms of Service](terms.html)

---

DataForte AB · Tant Gröns väg 54, 147 60 Uttran, Sweden · hello@dataforteab.com
