# Requirements: Password Generator App

**Defined:** 2026-04-27
**Core Value:** Generate a strong, random password instantly with one click.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Generation Engine

- [ ] **GEN-01**: User can generate a cryptographically random password using `crypto.getRandomValues`
- [ ] **GEN-02**: User can configure password length (range: 8–128, default: 16)
- [ ] **GEN-03**: User can select which character types to include: uppercase letters, lowercase letters, numbers, symbols
- [ ] **GEN-04**: At least one character type must always remain active (last-active guard)
- [ ] **GEN-05**: User can regenerate a new password without changing current settings
- [ ] **GEN-06**: User can toggle exclusion of ambiguous characters (0, O, l, I, 1) from the character pool

### Clipboard

- [ ] **CLIP-01**: User can copy the generated password to clipboard with one click
- [ ] **CLIP-02**: Copy button provides visual confirmation (label changes for 2 seconds)
- [ ] **CLIP-03**: Clipboard fallback works when `navigator.clipboard` API is unavailable

### Strength Indicator

- [ ] **STR-01**: User sees a visual strength indicator (bar + label) updated on every generation
- [ ] **STR-02**: Strength score reflects both password length and character variety

### UI & Accessibility

- [ ] **UI-01**: App is fully usable via keyboard (tab navigation, Enter/Space for controls)
- [ ] **UI-02**: App is responsive and usable on mobile and desktop
- [ ] **UI-03**: Password output field is read-only (cannot be manually edited)
- [ ] **UI-04**: Screen readers can announce generated password and strength level (ARIA live region)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Advanced Features

- **ADV-01**: User can save favorite password configurations as presets
- **ADV-02**: User can generate multiple passwords at once (batch mode)
- **ADV-04**: User can set a custom character set

### History

- **HIST-01**: App stores last 5 generated passwords in session (no persistence)

## Out of Scope

| Feature | Reason |
|---------|--------|
| User accounts / login | Simple utility — no persistence needed, adds friction |
| Password vault / storage | Requires auth + security hardening; out of v1 scope |
| Browser extension | Distribution complexity; web-first for v1 |
| Backend / server | Client-side only; passwords never leave the browser |
| Password sharing | No server; out of scope |
| Breach check (HIBP) | Requires network call; privacy trade-off; v2+ |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| GEN-01 | Phase 2 | Pending |
| GEN-02 | Phase 2 | Pending |
| GEN-03 | Phase 2 | Pending |
| GEN-04 | Phase 2 | Pending |
| GEN-05 | Phase 2 | Pending |
| GEN-06 | Phase 2 | Pending |
| CLIP-01 | Phase 3 | Pending |
| CLIP-02 | Phase 3 | Pending |
| CLIP-03 | Phase 3 | Pending |
| STR-01 | Phase 3 | Pending |
| STR-02 | Phase 3 | Pending |
| UI-01 | Phase 4 | Pending |
| UI-02 | Phase 4 | Pending |
| UI-03 | Phase 4 | Pending |
| UI-04 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 15 total
- Mapped to phases: 15 ✓
- Unmapped: 0

---
*Requirements defined: 2026-04-27*
*Last updated: 2026-04-27 — GEN-06 (exclude ambiguous characters toggle) promoted from v2 ADV-03 to v1*
