# Cloud Posture Dashboard

AccuKnox Product Management Trainee assignment · Option 1 · Aakansha Kansal

## Problem statement

Cloud security analysts need to compare misconfigurations across AWS, Azure and Google Cloud accounts. During a daily review, severity alone leaves an important question unanswered. Which finding should I investigate first, given the affected environment, exposure and likely impact? A shared view should let an analyst narrow the list and explain the next action without switching between provider consoles.

## Primary user

A cloud security analyst who monitors several production and non-production accounts. The analyst understands security findings, verifies the risk and coordinates with the team that owns the affected resource. They need to see which accounts were scanned recently, where the issue was found and who can investigate or act on it. This persona is a design assumption to validate with users.

## Try the working demo

Open `cloud-posture-demo.html` in a browser. It runs locally without an install, an account or a cloud connection.

1. On Overview, select **View critical in production**.
2. On Findings, use Provider or Account to narrow the two matching issues.
3. Open the customer exports finding to see what the sample scan observed, the potential impact and who owns it. Use Back to return to the same filters.

## Wireframes and write-up

- [Annotated wireframes](wireframes.pdf)
- [One-page product write-up](product-writeup.pdf)
- [Figma wireframes](https://www.figma.com/design/f6zmS19Z4WJbS5AYZhMFX4/Untitled?node-id=0-1)
- [Figma source files](figma/)

The overview takes the analyst from 24 open findings to two critical production findings. The findings screen keeps the applied filters visible. The detail screen shows what the scan observed, why the exposure matters and who owns the resource. The two findings share a severity label, so the analyst uses context about the resource to make the decision. All figures and cloud resources are fictional.

## Development discussion

| Action item | Acceptance check |
|---|---|
| Normalize findings from AWS, Azure and GCP. Retain the native finding ID and map account, environment, severity, resource, last observed time and owner where available. | Repeated scans update the same finding. Unknown environment or owner stays explicitly unknown. |
| Build account-scoped queries for summary counts and findings. Apply the same authorization rules to both. | A user sees only authorized accounts. The shortcut count matches the filtered list at the same snapshot, and opening a finding then going back restores filters and sort. |
| Expose per-account scan freshness. Agree on a scan schedule and a threshold with engineering. | A delayed scan displays the last successful scan. An unavailable scan is distinguishable from an account with zero findings. |
| Track review steps and test the prototype with analysts. | Record events for opening the overview, applying filters and opening a finding. Use observed task completion to assess correct prioritization without logging cloud resource names in analytics events. |
