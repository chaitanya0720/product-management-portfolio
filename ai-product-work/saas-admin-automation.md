# Automating SaaS user management without APIs

**Type:** research assignment for a SaaS management use case (2025) · **Status:** research proposal, nothing built

## Problem
Some SaaS apps offer no API for listing, adding or removing users, so admins do it by hand.

## Proposal
Browser automation (for example Playwright) combined with AI-based detection of interface elements, so the flow survives layout changes.

## Risks I would address before going further
- Vendor terms may forbid automated access.
- CAPTCHA and MFA should hand off to an authorised person, not be bypassed. This revises my original proposal.
- Removing a user is destructive: require preview, approval and an audit log.
- Start read-only, and measure extraction accuracy before allowing any changes.
