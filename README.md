# SunsetWatch API Deprecation Feed

A free JSON feed of API deprecations, end-of-life announcements, breaking changes, security advisories, and pricing changes from official vendor changelogs and release notes. Use it to track changes across your stack, build an internal dashboard, or flag notices for a dependency review.

[Browse the JSON](./deprecations.json) · [Raw JSON](https://raw.githubusercontent.com/sunsetwatch/SunsetWatch/main/deprecations.json) · [Compare plans](https://sunsetwatch.dev/pricing/)

## Get started

Download the feed and pull out breaking changes and deprecations for Cloudflare and GitHub. Swap in the vendor IDs you want to track.

```bash
curl -fsSL https://raw.githubusercontent.com/sunsetwatch/SunsetWatch/main/deprecations.json |
  jq '.records[]
      | select(.vendor == "cloudflare" or .vendor == "github")
      | select(.severity == "BREAKING" or .severity == "DEPRECATION")
      | {vendor, title, effective_date, action_required, source_url}'
```

## What’s in the feed

The file contains up to 100 recent notices across all monitored vendors. `record_count` is the number of notices in the current snapshot. The production pipeline refreshes this mirror when it publishes an update.

| Field | What it tells you |
| --- | --- |
| `record_id` | ID you can use to deduplicate notices across snapshots |
| `vendor`, `product` | Vendor and product covered by the notice |
| `severity` | Notice category, such as `BREAKING`, `DEPRECATION`, `SECURITY`, or `PRICING` |
| `affected_versions` | Versions identified in the announcement, when available |
| `effective_date`, `has_explicit_date` | Date the change takes effect and whether the source gave an explicit date |
| `summary`, `action_required` | What changed and any action teams should take |
| `source_url` | Link to the official announcement |

SunsetWatch checks official vendor feeds and release notes. Summaries are AI-assisted and verified against the original sources. Follow `source_url` for the vendor’s latest deadlines and migration instructions.

## Full history and filtered alerts

SunsetWatch Pro includes a queryable API for the full archive, vendor- and severity-filtered alerts, Slack and Discord delivery, and a private sunset calendar. [See SunsetWatch plans and pricing](https://sunsetwatch.dev/pricing/).
