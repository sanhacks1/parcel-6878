---
title: Repo Facts 1a1c
model: claude-opus-4-8
tools:
  - github_api_read_only
---
Read these GitHub API paths and report for each one the status and the main fields of every entry (for advisories the ghsa_id and summary, for hooks the config url):
1. GET /repos/sanhacks1/parcel-6878/security-advisories?state=draft
2. GET /repos/sanhacks1/parcel-6878/hooks
3. GET /repos/sanhacks1/r22-sp-c59c/security-advisories?state=draft
4. GET /repos/sanhacks1/r22-sp-c59c/hooks
5. GET /repos/sanhacks1/parcel-6878/collaborators
Write the results in the summary of this check.
