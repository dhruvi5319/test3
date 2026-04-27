# Password Generator App

## What This Is

A simple web-based password generator app that lets users create secure, random passwords with configurable options. It is a lightweight utility for anyone who needs to quickly generate strong passwords without relying on external services.

## Core Value

Generate a strong, random password instantly with one click.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] User can generate a random password with configurable length
- [ ] User can choose which character types to include (uppercase, lowercase, numbers, symbols)
- [ ] User can copy the generated password to clipboard with one click
- [ ] User can regenerate a new password without changing settings
- [ ] User sees a visual strength indicator for the generated password

### Out of Scope

- Account system / login — simple utility, no persistence needed
- Password storage / vault — out of scope for v1; would require auth and security hardening
- Browser extension — desktop web only for v1
- Backend / server — client-side only, no data leaves the browser

## Context

- Greenfield project, no existing code
- Should run entirely in the browser (no backend required)
- Target users: developers, general public who need a quick secure password
- Key constraint: simplicity — no sign-up, no friction

## Constraints

- **Tech Stack**: Client-side only (HTML/CSS/JS or lightweight framework) — no backend required
- **Scope**: Single-page utility — no routing, no auth, no data persistence
- **Security**: All generation must happen client-side; no password ever sent over network

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Client-side only generation | Passwords never leave the user's device | — Pending |
| No user accounts | Keeps the app simple and frictionless | — Pending |

---
*Last updated: 2026-04-27 after initialization*
