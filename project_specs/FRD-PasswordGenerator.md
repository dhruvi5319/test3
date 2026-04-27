# FRD — Password Generator App

**Document ID:** FRD-PasswordGenerator  
**Version:** 1.1  
**Date:** 2026-04-27  
**Status:** Draft  
**Based on:** PRD-PasswordGenerator v1.1

---

## Table of Contents

1. [Password Generation Engine (F0)](#1-password-generation-engine-f0)
2. [Configurable Password Length (F1)](#2-configurable-password-length-f1)
3. [Character Type Selection (F2)](#3-character-type-selection-f2)
4. [One-Click Copy to Clipboard (F3)](#4-one-click-copy-to-clipboard-f3)
5. [Regenerate Password (F4)](#5-regenerate-password-f4)
6. [Password Strength Indicator (F5)](#6-password-strength-indicator-f5)
7. [Responsive & Accessible UI (F6)](#7-responsive--accessible-ui-f6)
8. [Exclude Ambiguous Characters Toggle (F7)](#8-exclude-ambiguous-characters-toggle-f7)
9. [Client-Side Architecture](#9-client-side-architecture)
10. [State Model](#10-state-model)
11. [Error & Edge Case Handling](#11-error--edge-case-handling)
12. [Browser Compatibility](#12-browser-compatibility)

---

## 1. Password Generation Engine (F0)

**Description:** The Password Generation Engine is the core logic module responsible for producing a cryptographically secure random password from a dynamically composed character pool. It is driven exclusively by the browser's `crypto.getRandomValues` API, ensuring that no password character selection ever relies on `Math.random()` or any other non-cryptographic source. This engine is the foundation all other features depend on — without it, the app has no function.

**Terminology:**
- **Character pool:** The full set of characters eligible to appear in the generated password, assembled from all currently active character type groups
- **Character group:** One of four named subsets — Uppercase (A–Z), Lowercase (a–z), Numbers (0–9), Symbols (`!@#$%^&*()-_=+[]{}|;:,.<>?`)
- **Generation event:** Any action that triggers a new password to be produced (page load, regenerate button, length change, character type toggle)
- **`crypto.getRandomValues`:** The Web Crypto API method used as the sole source of randomness; produces cryptographically strong random integers
- **Pool index:** A random integer in the range `[0, pool.length)` used to select a character from the pool

**Sub-features:**
- Auto-generate a password immediately on page load using default settings
- Compose the character pool dynamically from active character type selections before each generation
- Select each password character by mapping a random value from `crypto.getRandomValues` to a pool index (unbiased, rejection-sampling or modulo-reduction approach)
- Prevent generation when no character types are active (guarded at the character type toggle level — see F2)
- Expose a `generatePassword(length, options)` function callable by all other features

**Process:**
1. Read the current length value (integer, 8–128) from app state
2. Read the active character type flags (uppercase, lowercase, numbers, symbols) from app state
3. Build the character pool string by concatenating the character sets of all active types
4. Validate that the pool is non-empty (length ≥ 1); if empty, abort and surface an error (this should never occur if F2 guard is in place)
5. Allocate a `Uint32Array` of size equal to the target password length
6. Call `crypto.getRandomValues(array)` to fill the array with cryptographically secure random 32-bit integers
7. For each integer, compute `index = value % pool.length` to select a character from the pool
8. Concatenate the selected characters into the password string
9. Update the displayed password output in the UI
10. Trigger a strength re-evaluation (F5)

**Inputs:**
- `length` (integer, required): Desired password length; must be in range 8–128
- `useUppercase` (boolean, required): Whether uppercase letters (A–Z) are included in the pool
- `useLowercase` (boolean, required): Whether lowercase letters (a–z) are included in the pool
- `useNumbers` (boolean, required): Whether digits (0–9) are included in the pool
- `useSymbols` (boolean, required): Whether symbols are included in the pool; symbol set: `!@#$%^&*()-_=+[]{}|;:,.<>?`

**Outputs:**
- `password` (string): A randomly generated password of exactly `length` characters, drawn only from the active character pool
- `generatedAt` (timestamp): The time the password was generated (used internally to track freshness, not displayed)

**Validation:**
- `length` must be an integer between 8 and 128 inclusive; reject non-integer, out-of-range, or non-numeric values
- At least one of `useUppercase`, `useLowercase`, `useNumbers`, `useSymbols` must be `true`; generation must not proceed with an empty pool
- `crypto.getRandomValues` must be available in the browser; if absent, generation is blocked and a visible error is shown (see Error States)
- The output password length must exactly equal the requested `length` — verified internally before display

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Web Crypto API unavailable | `window.crypto` or `window.crypto.getRandomValues` is `undefined` on page load | Replace password output area with a warning banner: *"Your browser does not support secure password generation. Please upgrade to a modern browser."* Disable the Generate and Regenerate buttons. |
| Empty character pool | All character type toggles somehow deactivated (bypass of F2 guard) | Log a console error; do not update the displayed password; keep the previous password visible; surface an inline error message: *"Please select at least one character type."* |
| Invalid length value | `length` is NaN, < 8, > 128, or non-integer (e.g., injected via direct DOM manipulation) | Clamp or reject: values < 8 are clamped to 8; values > 128 are clamped to 128; non-numeric values are reset to the default of 16 |

---

## 2. Configurable Password Length (F1)

**Description:** This feature provides the user interface controls for selecting the desired password length before or after generation. It consists of a linked slider and numeric input field that stay in sync with each other at all times. Any change to either control immediately updates app state and triggers a new password generation so the user always sees a result matching their selected length.

**Terminology:**
- **Length slider:** A range input (`<input type="range">`) providing a drag-based length control
- **Length input:** A numeric text field (`<input type="number">`) providing a precise keyboard-entry control
- **Sync:** The behaviour where changing one control (slider or input) immediately updates the other to display the same value
- **Clamp:** Forcing a value to the nearest valid bound when it falls outside the allowed range (8 or 128)

**Sub-features:**
- Range slider for drag-based length selection
- Numeric input field for keyboard-based length entry
- Two-way sync between slider and numeric input
- Instant regeneration on any confirmed length change
- Display of the current length value adjacent to the controls

**Process:**
1. On page load, both the slider and numeric input are initialised to the default value of **16**
2. The current length value is displayed in a read-only label adjacent to the controls
3. When the user drags the slider:
   a. Read the slider's current integer value
   b. Update the numeric input field to match
   c. Update the length display label
   d. Update app state
   e. Trigger password regeneration (F0)
4. When the user types in the numeric input:
   a. While the field is focused and being typed in, do not regenerate on every keystroke — wait for blur or Enter key press to avoid flickering
   b. On blur or Enter key: parse the entered value as an integer
   c. Clamp the value to [8, 128] if out of range; reset to 16 if non-numeric
   d. Update the slider position to match the clamped value
   e. Update the length display label
   f. Update app state
   g. Trigger password regeneration (F0)
5. The slider and numeric input remain visually and programmatically in sync at all times

**Inputs:**
- Slider drag event: `value` (integer, 8–128) from `<input type="range" min="8" max="128" step="1">`
- Numeric input entry: raw string from `<input type="number" min="8" max="128">` — must be parsed and validated before use

**Outputs:**
- Updated slider position reflecting the active length
- Updated numeric input value reflecting the active length
- Updated length display label (e.g., "16 characters")
- A newly generated password via F0 using the updated length

**Validation:**
- Minimum value: **8** (passwords shorter than 8 characters are considered insecure and are not supported)
- Maximum value: **128** (avoids excessively long passwords that may exceed site limits)
- Step: **1** (integer values only; fractional lengths are not permitted)
- Default value: **16**
- Out-of-range values entered via the numeric input are silently clamped: values < 8 become 8, values > 128 become 128
- Non-numeric strings entered via the numeric input are reset to **16** after blur/Enter
- Empty string in the numeric input (user clears the field) is treated as invalid; reset to **16** on blur

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Value below minimum | User types a number less than 8 (e.g., "3") and presses Enter or blurs | Field snaps to 8; slider moves to position 8; password regenerates at length 8 |
| Value above maximum | User types a number greater than 128 (e.g., "500") and presses Enter or blurs | Field snaps to 128; slider moves to position 128; password regenerates at length 128 |
| Non-numeric input | User types letters or special characters (e.g., "abc") and presses Enter or blurs | Field resets to 16; slider moves to position 16; password regenerates at length 16 |
| Empty field | User clears the numeric input and blurs without typing a value | Field resets to 16; slider moves to position 16; password regenerates at length 16 |

---

## 3. Character Type Selection (F2)

**Description:** This feature provides four toggleable checkboxes that control which character categories are included in the password generation pool. All four are enabled by default. The feature enforces a hard constraint that at least one option must remain active at all times — the last active toggle cannot be deselected, preventing the generation engine from ever receiving an empty character pool.

**Terminology:**
- **Character type toggle:** A checkbox (or styled toggle switch) representing one of the four character groups
- **Active toggle:** A toggle that is currently checked/enabled, meaning its character group is included in the pool
- **Last active guard:** The logic that prevents deselecting a toggle when it is the only one currently active
- **Uppercase set:** Characters A B C D E F G H I J K L M N O P Q R S T U V W X Y Z (26 characters)
- **Lowercase set:** Characters a b c d e f g h i j k l m n o p q r s t u v w x y z (26 characters)
- **Number set:** Characters 0 1 2 3 4 5 6 7 8 9 (10 characters)
- **Symbol set:** Characters `! @ # $ % ^ & * ( ) - _ = + [ ] { } | ; : , . < > ?` (26 characters)

**Sub-features:**
- Uppercase toggle — includes A–Z in the pool
- Lowercase toggle — includes a–z in the pool
- Numbers toggle — includes 0–9 in the pool
- Symbols toggle — includes the defined symbol set in the pool
- Last-active guard — disables (not hides) the checkbox of the sole remaining active type
- Pool recomposition and immediate regeneration on any toggle change

**Process:**
1. On page load, all four toggles are initialised to **enabled (checked)**
2. When the user clicks a toggle to deactivate it:
   a. Count the number of currently active toggles
   b. If the count is **> 1** (more than one active): allow the deactivation; uncheck the toggle; recompose the character pool; trigger password regeneration (F0)
   c. If the count is **= 1** (this is the last active toggle): **block the deactivation** — prevent the checkbox from being unchecked; apply a `disabled` attribute to prevent further interaction; optionally show a brief tooltip: *"At least one character type must be selected"*
3. When the user clicks a toggle to activate it:
   a. Check the toggle; add its character set to the pool
   b. Re-evaluate the last-active guard: if more than one toggle is now active, remove `disabled` from all toggles
   c. Trigger password regeneration (F0)
4. After any toggle change, the character pool used by F0 is recomposed immediately before the next generation call

**Inputs:**
- `toggleId` (string): Identifier of the checkbox that was interacted with — one of `useUppercase`, `useLowercase`, `useNumbers`, `useSymbols`
- `checked` (boolean): The new intended state (true = active, false = inactive)
- Current active toggle count (derived from app state)

**Outputs:**
- Updated visual state of the four toggles (checked/unchecked/disabled)
- Recomposed character pool passed to the generation engine (F0)
- A newly generated password via F0 using the updated pool
- Updated strength indicator via F5

**Validation:**
- At least one of the four toggles must be in an active (`checked`) state at all times
- Deactivating the last active toggle must be silently blocked (no error message shown for this expected UX case — the disabled state communicates the constraint visually)
- Each toggle's state is boolean; no partial or intermediate states are permitted
- All four toggles must be active on initial page load

**Character Set Reference:**

| Toggle | ID | Characters | Count |
|---|---|---|---|
| Uppercase | `useUppercase` | A–Z | 26 |
| Lowercase | `useLowercase` | a–z | 26 |
| Numbers | `useNumbers` | 0–9 | 10 |
| Symbols | `useSymbols` | `!@#$%^&*()-_=+[]{}|;:,.<>?` | 26 |

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Attempt to deselect last active toggle | User unchecks the only remaining active checkbox | The checkbox remains checked; it receives the `disabled` attribute and a muted/greyed visual style; a tooltip on hover reads: *"At least one character type must be selected"* |
| All toggles re-activated | User activates a second toggle after last-active guard fired | The `disabled` attribute is removed from all toggles; all checkboxes become fully interactive again |

---

## 4. One-Click Copy to Clipboard (F4)

**Description:** This feature provides a single, prominent copy button that writes the currently displayed password to the user's system clipboard. It uses the modern asynchronous Clipboard API as the primary method, with a `document.execCommand('copy')` fallback for older or restricted browser environments. Success is communicated through a brief visual state change on the button itself, and failure prompts the user to copy manually.

> **Note:** This feature is labeled F3 in the PRD feature index. The functional label "F4" in this document header is a typographic convention — feature content maps to PRD F3.

**Terminology:**
- **Clipboard API:** The modern browser API (`navigator.clipboard.writeText`) for programmatic clipboard access; requires a secure context (HTTPS or localhost)
- **execCommand fallback:** The legacy `document.execCommand('copy')` method used when the Clipboard API is unavailable
- **Secure context:** A page served over HTTPS or from localhost; required for the Clipboard API to be available
- **Copy confirmation state:** The temporary visual state of the copy button indicating a successful copy (e.g., label changes to "Copied!")
- **Copy feedback duration:** The length of time the confirmation state is shown before reverting — defined as **2 seconds**

**Sub-features:**
- Copy button visible at all times when a password is displayed
- Primary copy path: `navigator.clipboard.writeText(password)`
- Fallback copy path: create a temporary `<textarea>`, select its content, call `document.execCommand('copy')`, then remove the element
- Success feedback: button label/icon changes to indicate success, reverts after 2 seconds
- Failure feedback: inline instruction to manually select and copy the password text

**Process:**
1. User clicks the copy button
2. Read the current password string from the displayed output element
3. Validate that the password string is non-empty (guard against edge case where output is blank)
4. Attempt primary copy path:
   a. Check that `navigator.clipboard` and `navigator.clipboard.writeText` are available
   b. Call `navigator.clipboard.writeText(password)` — this returns a Promise
   c. On Promise resolution (success): proceed to step 5
   d. On Promise rejection (failure): proceed to fallback (step 4e)
   e. Attempt fallback: create a hidden `<textarea>`, set its value to the password, append to DOM, call `select()` on it, call `document.execCommand('copy')`, remove element from DOM
   f. If fallback also fails: proceed to step 6 (failure state)
5. On successful copy:
   a. Change button label to "Copied!" (or swap icon to a checkmark)
   b. Apply a success CSS class (e.g., green tint or distinct background)
   c. After **2000ms**, revert the button to its default label and style
6. On copy failure (both primary and fallback exhausted):
   a. Display an inline instruction below the password output: *"Unable to copy automatically. Please select the password text and copy it manually (Ctrl+C / ⌘+C)."*
   b. The instruction auto-dismisses after **5 seconds** or on the next generation event

**Inputs:**
- User click event on the copy button
- `password` (string): The currently displayed password, read from the DOM output element

**Outputs:**
- Password string written to the system clipboard (on success)
- Visual confirmation state on the copy button for 2 seconds (on success)
- Inline fallback instruction message (on failure)

**Validation:**
- The password string must be non-empty before attempting to copy; if the output is empty (which should not normally occur), the copy button click is a no-op
- The copy operation must not modify or re-generate the password — it reads and copies the existing displayed value only
- Copy feedback must revert to the default state after exactly 2 seconds regardless of subsequent user actions (timer should not be cancelled by unrelated events)

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Clipboard API unavailable | `navigator.clipboard` is `undefined` (non-HTTPS, old browser) | Fallback path is attempted silently; if fallback also fails, show manual copy instruction |
| Clipboard API permission denied | Browser denies clipboard write permission | Fallback path is attempted; if both fail, show manual copy instruction |
| execCommand fallback fails | `document.execCommand('copy')` returns `false` | Show inline manual copy instruction: *"Unable to copy automatically. Please select and copy manually."* |
| Empty password on copy | Password output is empty string (should not occur normally) | Copy button click is ignored; no feedback shown |

---

## 5. Regenerate Password (F4)

**Description:** This feature provides a dedicated regenerate action that produces a new password using the exact current configuration — the same length and the same active character types — without requiring the user to change any settings. It is the primary interaction for users who want a different password variation without altering their preferences.

> **Note:** This feature is labeled F4 in the PRD feature index.

**Terminology:**
- **Regenerate action:** Any trigger that calls the generation engine with the current unchanged app state to produce a new password
- **Current configuration:** The snapshot of `length`, `useUppercase`, `useLowercase`, `useNumbers`, `useSymbols` values at the moment of the regenerate trigger

**Sub-features:**
- Regenerate button (and/or keyboard shortcut) that triggers new generation
- Preservation of all current settings during regeneration
- Instant UI update with the newly generated password
- Automatic strength indicator refresh after each regeneration

**Process:**
1. User clicks the Regenerate button (or activates the keyboard shortcut — see F6)
2. Read the current app state snapshot: `{ length, useUppercase, useLowercase, useNumbers, useSymbols }`
3. Confirm the state is valid (length in range, at least one character type active) — this should always be true if F1 and F2 are functioning correctly
4. Call `generatePassword(length, options)` (F0) with the unchanged state
5. Update the password display output with the new password string
6. Trigger strength re-evaluation (F5) with the new password
7. If the copy button was in a "Copied!" confirmation state, revert it to default (the previous password has been replaced)

**Inputs:**
- User click on the Regenerate button (primary trigger)
- Current app state (read internally — no user-supplied inputs required)

**Outputs:**
- A new password string displayed in the output area
- The previous password is replaced with no undo capability
- Updated strength indicator reflecting the new password
- Copy button reverted to default state if it was showing "Copied!"

**Validation:**
- The regenerate action must always use the current length and character type settings without modification
- The newly generated password must never be identical to the previous password by design intent — however, since generation is random, accidental duplicates are statistically possible and are not treated as errors
- The regenerate action must not reset or alter any user-configured settings (length or toggles)

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Crypto API unavailable | `crypto.getRandomValues` not available (detected on load) | Regenerate button is disabled; the warning banner from F0 is displayed |
| Regeneration with empty pool (guard bypass) | All toggles somehow inactive when regenerate is triggered | Regeneration is aborted; inline error shown: *"Please select at least one character type."* Previous password remains displayed |

---

## 6. Password Strength Indicator (F5)

**Description:** The Password Strength Indicator is a real-time visual feedback component that evaluates and displays the strength of the currently generated password based on two measurable factors: its length and the number of distinct character type groups actively included. It presents a human-readable label and a colour-coded progress indicator that updates immediately on every generation event, length change, or character type toggle.

**Terminology:**
- **Strength score:** An integer value (1–4) computed from the combination of password length and number of active character types
- **Strength tier:** One of four human-readable ratings — **Weak**, **Fair**, **Strong**, **Very Strong** — mapped from the strength score
- **Active type count:** The number of character type toggles currently in the checked state (integer 1–4)
- **Strength bar:** A visual progress indicator (full-width bar or segmented bar) whose fill level and colour reflect the current strength tier

**Sub-features:**
- Strength score calculation using length and active character type count
- Four-tier strength label display: Weak / Fair / Strong / Very Strong
- Colour-coded strength bar that updates in real time
- Instant update triggered by any generation event (F0), length change (F1), or toggle change (F2)

**Strength Scoring Matrix:**

The strength score is derived from a combination of `length` and `activeTypeCount` (number of active character types, 1–4):

| Condition | Strength Tier | Label | Bar Color | Bar Fill |
|---|---|---|---|---|
| `length < 8` *(should not occur — clamped by F1)* | — | — | — | — |
| `length` 8–11 AND `activeTypeCount` 1–2 | 1 — Weak | **Weak** | Red (`#e53e3e`) | 25% |
| `length` 8–11 AND `activeTypeCount` 3–4 | 2 — Fair | **Fair** | Orange (`#dd6b20`) | 50% |
| `length` 12–15 AND `activeTypeCount` 1–2 | 2 — Fair | **Fair** | Orange (`#dd6b20`) | 50% |
| `length` 12–15 AND `activeTypeCount` 3–4 | 3 — Strong | **Strong** | Yellow-Green (`#68d391`) | 75% |
| `length` 16–19 AND `activeTypeCount` 1–2 | 2 — Fair | **Fair** | Orange (`#dd6b20`) | 50% |
| `length` 16–19 AND `activeTypeCount` 3–4 | 3 — Strong | **Strong** | Yellow-Green (`#68d391`) | 75% |
| `length` ≥ 20 AND `activeTypeCount` 1–2 | 3 — Strong | **Strong** | Yellow-Green (`#68d391`) | 75% |
| `length` ≥ 20 AND `activeTypeCount` 3–4 | 4 — Very Strong | **Very Strong** | Green (`#38a169`) | 100% |

> **Simplified scoring rule:** Score = clamp( floor(length/12) + activeTypeCount - 1, 1, 4 ). Implementors may use this formula or the matrix above — the matrix is authoritative for exact tier boundaries.

**Process:**
1. Receive the current password string, `length`, and `activeTypeCount` as inputs (either passed directly or read from app state)
2. Determine the strength tier using the scoring matrix above
3. Update the strength label text (e.g., "Strong")
4. Update the strength bar's CSS width and background colour to match the tier
5. Update any ARIA attributes on the bar (`aria-valuenow`, `aria-label`) for screen reader accessibility
6. Apply the appropriate CSS class to the label element for colour styling

**Inputs:**
- `password` (string): The currently generated password (used for length calculation)
- `length` (integer): The current configured length from app state
- `activeTypeCount` (integer, 1–4): Count of enabled character type toggles

**Outputs:**
- Strength label text: one of "Weak", "Fair", "Strong", "Very Strong"
- Strength bar fill percentage: 25%, 50%, 75%, or 100%
- Strength bar background colour corresponding to the tier
- ARIA attributes updated on the strength bar element

**Validation:**
- The strength indicator must always reflect the *current* password state — it must never lag behind after a generation, length change, or toggle event
- `activeTypeCount` must be between 1 and 4 inclusive (enforced by F2)
- `length` must be between 8 and 128 inclusive (enforced by F1)
- The strength calculation is advisory and informational only — it does not block generation or any user action

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Strength update called with invalid length | Length is out of range (should not occur if F1 is in place) | Clamp length to [8, 128] before scoring; display the score for the clamped value |
| Strength update called with zero active types | `activeTypeCount` is 0 (should not occur if F2 is in place) | Default to score tier 1 (Weak); display "Weak" |

---

## 7. Responsive & Accessible UI (F6)

**Description:** The application UI must render correctly and remain fully usable across a range of common screen sizes, from mobile phones to desktop monitors. It must also meet WCAG 2.1 AA accessibility standards so that users relying on keyboard navigation or assistive technologies such as screen readers can use all features without impediment. Responsiveness and accessibility are non-negotiable quality requirements for any public release.

**Terminology:**
- **Viewport breakpoints:** Screen width thresholds at which the layout adjusts — Mobile: < 480px, Tablet: 480px–768px, Desktop: > 768px
- **ARIA label:** An `aria-label` or `aria-labelledby` attribute on an interactive element providing a text description for screen readers
- **Focus ring:** The visible outline shown on a focused interactive element; must be visible and not suppressed
- **WCAG AA:** Web Content Accessibility Guidelines 2.1, Level AA — the minimum accessibility standard targeted
- **Tab order:** The sequence in which keyboard focus moves through interactive elements when the Tab key is pressed
- **Color contrast ratio:** The ratio between foreground text colour and background colour; WCAG AA requires ≥ 4.5:1 for normal text, ≥ 3:1 for large text

**Sub-features:**
- Single-column responsive layout that scales gracefully from 320px to 2560px viewport widths
- Keyboard navigation — all interactive controls reachable and operable via Tab, Enter, and Space keys
- ARIA labels on all interactive elements (slider, checkboxes, buttons, strength bar)
- Sufficient colour contrast on all text and interactive elements (WCAG AA)
- Focus ring visible on all focusable elements
- Logical tab order that follows visual layout flow
- No layout overflow or horizontal scrollbar on any supported viewport

**Layout Specification:**

| Viewport | Layout | Notes |
|---|---|---|
| Mobile (< 480px) | Single-column, full-width controls | Slider full width; controls stacked vertically |
| Tablet (480px–768px) | Single-column, centred card | Max width 480px; padding 16px |
| Desktop (> 768px) | Centred card, fixed max width | Max width 540px; padding 24px; vertically centred on page |

**ARIA Requirements:**

| Element | Required ARIA Attribute | Example Value |
|---|---|---|
| Length slider | `aria-label`, `aria-valuemin`, `aria-valuemax`, `aria-valuenow` | `aria-label="Password length"`, `aria-valuenow="16"` |
| Uppercase toggle | `aria-label` | `"Include uppercase letters"` |
| Lowercase toggle | `aria-label` | `"Include lowercase letters"` |
| Numbers toggle | `aria-label` | `"Include numbers"` |
| Symbols toggle | `aria-label` | `"Include symbols"` |
| Exclude ambiguous toggle | `aria-label` | `"Exclude ambiguous characters: 0, O, l, I, 1"` |
| Copy button | `aria-label` | `"Copy password to clipboard"` |
| Regenerate button | `aria-label` | `"Generate new password"` |
| Strength bar | `role="progressbar"`, `aria-valuemin`, `aria-valuemax`, `aria-valuenow`, `aria-label` | `aria-label="Password strength"`, `aria-valuenow="75"` |
| Password output | `aria-label`, `aria-live="polite"` | `aria-label="Generated password"` — live region so screen readers announce changes |

**Keyboard Interaction Map:**

| Key | Target Element | Action |
|---|---|---|
| `Tab` | All interactive elements | Move focus forward through tab order |
| `Shift+Tab` | All interactive elements | Move focus backward through tab order |
| `Enter` or `Space` | Copy button | Trigger copy action |
| `Enter` or `Space` | Regenerate button | Trigger regeneration |
| `Enter` or `Space` | Character type checkboxes | Toggle checkbox state |
| `Arrow Left / Right` | Length slider | Decrease / increase length by 1 |
| `Home` / `End` | Length slider | Jump to minimum (8) / maximum (128) |
| `Enter` | Numeric length input | Confirm value and trigger regeneration |

**Process:**
1. On page load, the layout renders in the appropriate mode for the current viewport width
2. All interactive elements are present in the DOM with correct ARIA attributes applied
3. The password output element has `aria-live="polite"` so screen readers announce new passwords after generation
4. The length slider's `aria-valuenow` attribute is updated programmatically each time the length changes
5. The strength bar's `aria-valuenow` is updated to reflect the current bar fill percentage after each strength evaluation
6. When the copy button transitions to "Copied!" state, the updated label is announced to screen readers via the button's accessible name change
7. The layout reflows without overflow at any viewport width between 320px and 2560px

**Validation:**
- All interactive elements must pass automated WCAG AA audit (e.g., axe-core) with zero violations
- Colour contrast of text on background must be ≥ 4.5:1 for body text; ≥ 3:1 for large text and UI components
- No interactive element may have its focus ring suppressed via `outline: none` without a custom visible focus style replacement
- The `aria-live="polite"` region on the password output must not be set to `assertive` — aggressive interruption of screen reader speech is not acceptable

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Viewport too narrow for layout | Viewport width < 320px | Layout must not overflow or clip; minimum supported width is 320px; below this, horizontal scroll is acceptable |
| Focus ring suppressed by CSS reset | A global `* { outline: none }` rule present | This must not be present; all focusable elements must have a visible focus indicator |

---

## 8. Exclude Ambiguous Characters Toggle (F7)

**Description:** This feature adds an opt-in toggle that removes visually ambiguous characters from the active character pool before password generation. The goal is to eliminate characters that look alike in many fonts (e.g., digit `0` vs. letter `O`, digit `1` vs. lowercase `l` vs. uppercase `I`), reducing transcription errors when a user reads and manually types a generated password. The toggle is off by default, preserving the full character set for users who do not need this safeguard.

**Requirement:** GEN-06

**Terminology:**
- **Ambiguous characters:** The five characters `0`, `O`, `l`, `I`, `1` — characters that are visually similar or identical in common monospace and proportional fonts and whose confusion can cause authentication failures
- **Ambiguous filter:** The logic that strips ambiguous characters from the composed character pool before passing it to the generation engine (F0)
- **Effective pool:** The character pool after the ambiguous filter has been applied (if active); this is what F0 receives
- **Toggle state:** `true` (filter active — ambiguous characters excluded) or `false` (filter inactive — full pool used, default)

**Ambiguous Character Reference:**

| Character | Set it belongs to | Confused with |
|---|---|---|
| `0` (zero) | Numbers | `O` (uppercase O) |
| `O` (uppercase O) | Uppercase | `0` (zero) |
| `l` (lowercase L) | Lowercase | `1` (one), `I` (uppercase I) |
| `I` (uppercase I) | Uppercase | `l` (lowercase L), `1` (one) |
| `1` (one) | Numbers | `l` (lowercase L), `I` (uppercase I) |

**Sub-features:**
- A single checkbox/toggle control labelled "Exclude ambiguous characters (0, O, l, I, 1)" (or equivalent)
- Off by default; user must explicitly opt in
- When active: strips the five ambiguous characters from the composed pool before each generation
- When toggled: immediately recomposes the pool and triggers password regeneration (F0)
- Does not alter the state of the character type toggles (F2); only affects the effective pool
- Interaction with last-active guard (GEN-04): if after filtering the effective pool becomes empty across all active sets, treat this as the same empty-pool guard scenario and surface the error from F0 (though this is practically impossible with the defined five characters)

**Process:**
1. On page load, the toggle is initialised to **off** (unchecked) — ambiguous characters are included
2. When the user enables the toggle:
   a. Set `excludeAmbiguous = true` in app state
   b. Recompose the effective character pool:
      - Build the base pool from all active character type sets (as in F0 step 3)
      - Strip any occurrence of `0`, `O`, `l`, `I`, `1` from the pool string
   c. Validate the effective pool is non-empty (guard — see Error States)
   d. Trigger password regeneration (F0) using the filtered pool
   e. Update the strength indicator (F5) with the new password
3. When the user disables the toggle:
   a. Set `excludeAmbiguous = false` in app state
   b. Recompose the pool without the ambiguous filter (full sets for all active types)
   c. Trigger password regeneration (F0)
4. Any subsequent generation event (length change, character type toggle, regenerate button) must respect the current `excludeAmbiguous` state — the filter is always applied (or not) based on the live toggle state
5. The ambiguous filter is applied **after** the pool is composed from active character types and **before** it is passed to `crypto.getRandomValues`-based selection in F0

**Inputs:**
- User toggle interaction (checkbox check/uncheck)
- `excludeAmbiguous` (boolean): Current state read from app state during every generation event
- Composed base pool (string): Output of the character-type selection stage in F0

**Outputs:**
- `excludeAmbiguous` state updated in app state
- Effective character pool (filtered string) passed to F0
- A newly generated password using the filtered pool
- Updated strength indicator reflecting the new password

**Validation:**
- The toggle state is strictly boolean; no intermediate state
- Toggling does not affect `useUppercase`, `useLowercase`, `useNumbers`, `useSymbols` — those remain independent
- The effective pool after filtering must not be empty; if it somehow is, the same guard behaviour as F0's empty-pool error applies
- After filtering, the pool must still satisfy the last-active guard from GEN-04 — at least one active character type must have a non-empty contribution to the effective pool

**Character Type Impact (when toggle is ON):**

| Character Type | Characters Removed | Remaining Count |
|---|---|---|
| Uppercase (26 chars) | `O`, `I` (2 chars) | 24 chars |
| Lowercase (26 chars) | `l` (1 char) | 25 chars |
| Numbers (10 chars) | `0`, `1` (2 chars) | 8 chars |
| Symbols (26 chars) | None | 26 chars (unchanged) |

**UI Specification:**
- Render as a checkbox with an associated `<label>` element
- Label text: `"Exclude ambiguous characters (0, O, l, I, 1)"`
- ARIA: `aria-label="Exclude ambiguous characters: 0, O, l, I, 1"` on the checkbox
- Positioned in the character type controls section, below the four character type toggles
- Default state: unchecked
- When checked, apply a subtle visual distinction (e.g., muted text on the removed characters) — optional enhancement

**Error States:**

| Scenario | Trigger | User-Visible Behavior |
|---|---|---|
| Effective pool empty after filtering | Ambiguous filter + active sets leave no characters (not possible with current character sets, but guarded) | Inline error: *"No characters remain after excluding ambiguous characters. Please enable more character types."* Toggle reverts to unchecked; previous password remains displayed |
| Toggle interacted while Crypto API unavailable | `cryptoAvailable` is `false` (F0 blocked) | Toggle is disabled alongside Generate/Regenerate buttons; no interaction possible |

---

## 9. Client-Side Architecture

This app is entirely client-side with no backend, no API, no database, and no network requests after initial page load. All logic is implemented in the browser.

**Module Structure (recommended):**
- `app.js` — Entry point; initialises state, wires event listeners, calls initial generation on load
- `generator.js` — `generatePassword(length, options)` — pure function; contains all F0 logic
- `strength.js` — `calculateStrength(length, activeTypeCount)` — pure function; returns `{ score, label, color, fill }`
- `clipboard.js` — `copyToClipboard(text)` — handles Clipboard API and fallback; returns a Promise
- `ui.js` — DOM manipulation helpers; updates password output, strength bar, button states

**State Model (see Section 10 for full spec):**
- App state is held in a single plain JS object in memory
- No `localStorage`, no `sessionStorage`, no cookies
- State resets entirely on page reload

**Event Flow:**
```
User interaction → Event listener → State update → generatePassword() → updateUI()
                                                 ↘ calculateStrength() → updateStrengthUI()
```

---

## 10. State Model

The complete application state is a single flat object. No state is persisted between sessions.

**State Object Definition:**

| Property | Type | Default | Description |
|---|---|---|---|
| `length` | integer | `16` | Current configured password length |
| `useUppercase` | boolean | `true` | Uppercase letters included in pool |
| `useLowercase` | boolean | `true` | Lowercase letters included in pool |
| `useNumbers` | boolean | `true` | Numbers included in pool |
| `useSymbols` | boolean | `true` | Symbols included in pool |
| `password` | string | `""` | Currently displayed generated password |
| `isCopied` | boolean | `false` | Whether copy confirmation state is active |
| `copyTimerId` | integer \| null | `null` | Timer ID for the copy confirmation reset timeout |
| `cryptoAvailable` | boolean | `true` | Whether `crypto.getRandomValues` is available |
| `excludeAmbiguous` | boolean | `false` | Whether ambiguous characters (0, O, l, I, 1) are excluded from the pool |

**State Transitions:**

| Event | State Properties Changed |
|---|---|
| Page load | All properties initialised to defaults; `password` is set by initial generation |
| Slider moved | `length` updated; `password` updated by new generation |
| Numeric input confirmed | `length` updated (clamped); `password` updated by new generation |
| Toggle changed | `useUppercase` / `useLowercase` / `useNumbers` / `useSymbols` updated; `password` updated |
| Exclude ambiguous toggled | `excludeAmbiguous` updated; `password` updated by new generation with filtered pool |
| Regenerate clicked | `password` updated; `isCopied` reset to `false` |
| Copy clicked (success) | `isCopied` set to `true`; `copyTimerId` set; after 2s `isCopied` reset to `false` |
| Copy clicked (failure) | No state change; inline error message shown via DOM only |

---

## 11. Error & Edge Case Handling

### Global Error States

| Scenario | Detection Point | Behavior |
|---|---|---|
| `crypto.getRandomValues` unavailable | Checked once on page load in `app.js` initialisation | Set `cryptoAvailable = false` in state; render warning banner; disable Generate and Regenerate buttons |
| All character types deactivated (guard bypass) | Checked inside `generatePassword()` before pool construction | Abort generation; do not update displayed password; log console error; show inline message |
| Clipboard fully inaccessible (API + fallback both fail) | Inside `copyToClipboard()` Promise chain | Show manual copy instruction below password display for 5 seconds |

### Edge Cases

- **Page load on non-HTTPS:** `crypto.getRandomValues` is still available (it is not restricted to HTTPS); however, `navigator.clipboard` is not — the copy fallback path will be used
- **Rapid successive generation:** If the user clicks Regenerate very quickly (e.g., holding Enter), each call is processed independently; no debouncing is applied to Regenerate (it is intentional that each click produces a new password)
- **Copy button clicked before password generated:** Not possible in normal flow since a password is generated on page load; however, if `password` is somehow empty, the copy action is a no-op
- **User manually edits the password display:** The password output element should be `readonly` or non-editable (a `<span>` or `<input readonly>`) to prevent user modification of the displayed value
- **Very small viewport (< 320px):** Layout may scroll horizontally; this is accepted below the 320px minimum supported width
- **JavaScript disabled:** The app is non-functional without JavaScript; a `<noscript>` fallback message should be shown: *"This app requires JavaScript to function."*

---

## 12. Browser Compatibility

**Supported Browsers:** Latest 2 major versions of Chrome, Firefox, Safari, and Edge (as of release date).

| Feature | API Used | Fallback |
|---|---|---|
| Password generation | `crypto.getRandomValues` | None — block generation and show error if unavailable |
| Copy to clipboard | `navigator.clipboard.writeText` | `document.execCommand('copy')` via hidden `<textarea>` |
| Responsive layout | CSS Flexbox / Grid | Flexbox has broad support; no IE11 support required |
| ARIA / Accessibility | Native HTML + ARIA attributes | No fallback needed — native browser support in all targets |

**Feature Detection (not user-agent sniffing):**
- Detect `crypto.getRandomValues`: `typeof window.crypto !== 'undefined' && typeof window.crypto.getRandomValues === 'function'`
- Detect Clipboard API: `typeof navigator.clipboard !== 'undefined' && typeof navigator.clipboard.writeText === 'function'`
- Both checks performed once at app initialisation

---

## 13. Non-Functional Requirements (Client-Side Implications)

| NFR | Requirement | Client-Side Implementation Note |
|---|---|---|
| NFR-1 | Page load < 1s | No external JS libraries; single HTML file or minimal bundled assets; total page weight ≤ 100KB |
| NFR-2 | All generation uses `crypto.getRandomValues` | Enforced in `generator.js`; `Math.random` must never appear in generation logic |
| NFR-3 | Latest 2 versions of Chrome, Firefox, Safari, Edge | No IE11 polyfills; ES2020+ syntax acceptable |
| NFR-4 | WCAG 2.1 AA | Verified via axe-core audit in CI or manual browser testing |
| NFR-5 | Bundle ≤ 100KB uncompressed | No framework unless tree-shakeable; inline CSS/JS preferred for simplicity |
| NFR-6 | Vanilla JS preferred | Avoid runtime dependencies; if a framework is used it must contribute < 30KB to bundle |
| NFR-7 | No analytics, tracking, or external requests | No `<script src="...">` from CDNs at runtime; no `fetch()` or `XMLHttpRequest` calls; verified via DevTools Network panel |
| NFR-8 | Fully functional offline after first load | All assets must be self-contained; no CDN runtime dependencies |

---

*Related documents: PRD-PasswordGenerator.md · TechArch-PasswordGenerator.md · UserStories-PasswordGenerator.md*
