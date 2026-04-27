# Roadmap: Password Generator App

## Overview

Build a lightweight, client-side password generator that runs entirely in the browser. Starting from project scaffolding, the work progresses through the core generation engine, then clipboard and strength feedback, and finally UI polish and accessibility — delivering a fully functional, accessible single-page utility.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Setup** - Scaffold the project: HTML/CSS/JS structure, dev tooling, and static shell
- [ ] **Phase 2: Generation Engine** - Core password generation logic with all configurable options
- [ ] **Phase 3: Clipboard & Strength** - Copy-to-clipboard with confirmation and visual strength indicator
- [ ] **Phase 4: UI Polish & Accessibility** - Responsive layout, keyboard navigation, and screen reader support

## Phase Details

### Phase 1: Setup
**Goal**: A runnable project shell exists with static HTML/CSS/JS structure ready for feature development
**Depends on**: Nothing (first phase)
**Requirements**: (none — foundation work enabling all requirements)
**Success Criteria** (what must be TRUE):
  1. Opening `index.html` in a browser renders a visible page without errors
  2. Static page structure matches the intended app layout (password output area, controls, button)
  3. CSS baseline is in place (no raw unstyled elements)
  4. Project can be developed and previewed locally without a build step (or with a simple `npm start`)
**Plans**: TBD

Plans:
- [ ] 01-01: Scaffold HTML/CSS/JS project structure and dev environment

### Phase 2: Generation Engine
**Goal**: Users can generate and regenerate cryptographically random passwords with full character-type and length control
**Depends on**: Phase 1
**Requirements**: GEN-01, GEN-02, GEN-03, GEN-04, GEN-05, GEN-06
**Success Criteria** (what must be TRUE):
  1. User clicks "Generate" and a random password appears in the output field instantly
  2. User changes the length slider (8–128) and the next generated password matches that length
  3. User toggles character type checkboxes (uppercase, lowercase, numbers, symbols) and generated password only contains selected types
  4. User cannot deselect the last active character type (the last checkbox stays checked)
  5. User clicks "Regenerate" and gets a new password without touching any settings
  6. User enables "Exclude ambiguous characters" toggle and the generated password contains none of: 0, O, l, I, 1
**Plans**: TBD

Plans:
- [ ] 02-01: Implement `crypto.getRandomValues`-based generation with length and character-type options
- [ ] 02-02: Wire up controls (length slider, character-type checkboxes, last-active guard) and regenerate button
- [ ] 02-03: Implement exclude-ambiguous-characters toggle and pool filtering logic

### Phase 3: Clipboard & Strength
**Goal**: Users get immediate feedback — one-click copy confirmation and a visual strength indicator — completing the core workflow
**Depends on**: Phase 2
**Requirements**: CLIP-01, CLIP-02, CLIP-03, STR-01, STR-02
**Success Criteria** (what must be TRUE):
  1. User clicks "Copy" and the password is placed on the clipboard
  2. Copy button label changes for 2 seconds (e.g., "Copied!") then reverts — without user action
  3. Copy still works when `navigator.clipboard` API is unavailable (fallback path)
  4. A strength bar and label (e.g., Weak / Fair / Strong / Very Strong) update every time a new password is generated
  5. Strength score visibly increases when user adds more character types or increases length
**Plans**: TBD

Plans:
- [ ] 03-01: Implement clipboard copy with visual confirmation and API fallback
- [ ] 03-02: Implement strength scoring algorithm and visual indicator (bar + label)

### Phase 4: UI Polish & Accessibility
**Goal**: The app is fully usable by keyboard and screen reader users and looks good on any screen size
**Depends on**: Phase 3
**Requirements**: UI-01, UI-02, UI-03, UI-04
**Success Criteria** (what must be TRUE):
  1. User can operate every control (generate, regenerate, copy, length, checkboxes) using only the keyboard (Tab, Enter, Space)
  2. App layout reflows correctly on a mobile screen (no horizontal scroll, controls remain usable)
  3. Password output field cannot be edited by the user (read-only)
  4. Screen reader announces the newly generated password and strength level after each generation (ARIA live region fires)
**Plans**: TBD

Plans:
- [ ] 04-01: Apply responsive CSS and enforce read-only password field
- [ ] 04-02: Add keyboard navigation support and ARIA live regions for screen readers

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Setup | 0/1 | Not started | - |
| 2. Generation Engine | 0/3 | Not started | - |
| 3. Clipboard & Strength | 0/2 | Not started | - |
| 4. UI Polish & Accessibility | 0/2 | Not started | - |
