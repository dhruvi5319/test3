# PERSONAS — Password Generator App

**Document ID:** PERSONAS-PasswordGenerator  
**Version:** 1.0  
**Date:** 2026-04-27  
**Status:** Draft  
**Related PRD:** PRD-PasswordGenerator.md  
**Derived From:** PRD Section 2 (Problem Statement), PRD Section 5 (Features), PROJECT.md (Context)

---

## 1. Persona Summary

| Persona ID | Name | Role | Primary Goal |
|---|---|---|---|
| PER-01 | Marcus Webb | Software Developer | Generate a cryptographically sound password instantly, with full control over format, and zero trust concerns about how the tool handles it |
| PER-02 | Linda Okafor | General / Non-Technical User | Create a strong password quickly without needing to understand security concepts or install anything |

---

## 2. Persona Profiles

---

### PER-01: Marcus Webb

**Role & Context:**

Marcus is a mid-level software developer at a SaaS company who regularly creates and rotates credentials — for staging environments, API keys, third-party service accounts, and personal accounts. He works on a desktop or laptop, switches between tools constantly throughout the day, and expects any utility he reaches for to be fast, unopinionated, and trustworthy. Marcus has encountered web-based password generators before but quietly distrusts them: he knows enough about HTTP traffic and server logging to wonder whether a tool is actually client-side-only. He typically opens tools in a browser tab, uses them in under 30 seconds, and moves on. He has no patience for landing pages, cookie banners, or sign-up prompts. When he needs a password that satisfies a specific site policy (e.g., "at least one symbol, no spaces, exactly 20 characters"), he wants to dial that in precisely and get a result immediately.

**Goals:**

- Generate a password in under 10 seconds that meets a specific length and character-type requirement (F0, F1, F2)
- Verify at a glance that the tool is genuinely client-side and not transmitting his password anywhere (NFR-2, NFR-7)
- Copy the result to clipboard in one action without having to select text manually (F3)
- Regenerate quickly until he gets a password that "feels right" or passes a mental check (F4)
- Understand the strength quality of the generated password relative to his security standards (F5)

**Pain Points:**

- Distrusts web-based generators that don't visibly prove they are client-side only — privacy concern with no transparency
- Generic generators with no configuration force him to use passwords that don't satisfy site-specific rules (e.g., character type restrictions, length limits)
- Multi-step tools with registration, ads, or redirects waste his time and break his flow
- `Math.random()`-based tools produce outputs that aren't suitable for security-critical use cases

**Technical Expertise:** Advanced — fluent in web technologies, understands cryptographic randomness, reads DevTools network panels, comfortable with browser security concepts

**Top Tasks:**

1. Set a specific password length (e.g., 24 characters) and select exact character types before generating (daily, critical)
2. Copy the generated password to clipboard with a single click (daily, critical)
3. Regenerate a new password with the same settings until satisfied (daily, high)
4. Visually verify the tool makes zero network requests (occasional, high)
5. Check the strength indicator to validate the output meets security expectations (occasional, medium)

**Success Criteria:**

- Can produce a correctly configured password and copy it to clipboard in under 15 seconds from page load
- Strength indicator reflects accurate quality rating based on length and character diversity
- Zero outbound network requests visible in DevTools during generation or copy (NFR-7)
- All five character-type and length controls are operable via keyboard alone (F6, NFR-4)

---

### PER-02: Linda Okafor

**Role & Context:**

Linda is a 42-year-old office administrator who manages accounts for a dozen work systems and personal services. She is not a technical user — she knows she should not reuse passwords but finds creating strong ones mentally taxing. She has tried using her browser's built-in password suggestions but doesn't trust that they'll be available across devices without a paid plan. She has also tried online generators before, but was put off by cluttered ads, confusing options, and once — a site that made her wonder if her password was being saved somewhere. Linda typically accesses the web on a Windows laptop at work and an iPhone at home. She wants to open a tool, get a good password, copy it, and be done. She does not want to read documentation, adjust settings she doesn't understand, or wonder whether she set things up correctly. The strength indicator is especially meaningful to Linda: it gives her the reassurance she needs that what she generated is actually good without requiring her to evaluate it herself.

**Goals:**

- Get a strong, ready-to-use password immediately on opening the page — no setup required (F0, F4)
- Understand at a glance whether the generated password is actually strong (F5)
- Copy the password to clipboard in one tap/click without selecting text (F3)
- Use the tool comfortably on a phone screen as well as a desktop browser (F6)
- Trust that the tool is safe to use and not sending her passwords anywhere

**Pain Points:**

- Existing generators are cluttered with ads, confusing toggles, and no guidance on whether the output is actually strong
- No instant feedback on password quality means she has to guess or rely on the generating site's reputation
- Reuses familiar but weak passwords because creating a new one feels effortful and she has no reliable tool
- Privacy concern: has encountered tools with unclear data practices and doesn't know if her passwords are logged

**Technical Expertise:** Basic — comfortable browsing, filling forms, and using apps; unfamiliar with security concepts; avoids anything requiring setup or technical knowledge

**Top Tasks:**

1. Open the tool and immediately see a strong password ready to use — no configuration required (daily, critical)
2. Read the strength indicator to confirm the password is safe to use (daily, critical)
3. Copy the password to clipboard with one tap (daily, critical)
4. Optionally regenerate until she gets one that "looks good" to her (occasional, medium)
5. Use the tool on a mobile phone without layout issues (weekly, high)

**Success Criteria:**

- A usable strong password is displayed on page load with no required interaction (F0 default behavior)
- Strength label is immediately readable and unambiguous (e.g., "Strong" in green) without technical explanation (F5)
- Copy action completes in one tap with visible confirmation on mobile (F3, F6)
- No WCAG AA violations on interactive elements — tool is navigable without expertise (NFR-4)
- Page loads in under 1 second on a standard mobile connection (NFR-1)

---

## 3. Persona Relationships

| Interaction | PER-01 Marcus | PER-02 Linda |
|---|---|---|
| **Use pattern** | Power configuration: adjusts length + character types before each use | Default flow: accepts defaults, reads strength indicator, copies |
| **Primary touchpoint** | F1 (length), F2 (character types), F5 (strength), F3 (copy) | F0 (auto-generate on load), F5 (strength), F3 (copy) |
| **Trust signal needed** | Zero network requests (DevTools-verifiable), crypto.getRandomValues usage | Clean UI, strength indicator confidence, no ads or sign-up prompts |
| **Device context** | Desktop browser (Chrome/Firefox), keyboard-first | Mixed: desktop at work, iPhone at home — touch + mouse |
| **Tolerance for friction** | Very low — any extra step breaks flow | Very low — any confusion causes abandonment |
| **Shared need** | Both require zero-friction copy-to-clipboard and genuine client-side privacy | ← Same |

Both personas converge on the same core flow: **generate → (optionally configure) → copy**. They diverge on the configuration step — Marcus actively uses it, Linda skips it. The UI must serve both without making the configuration layer feel mandatory or intimidating.

---

## 4. Feature-Persona Matrix

| Feature ID | Feature Name | PER-01 Marcus | PER-02 Linda |
|---|---|---|---|
| **F0** | Password Generation Engine | **Primary** | **Primary** |
| **F1** | Configurable Password Length | **Primary** | Secondary |
| **F2** | Character Type Selection | **Primary** | Secondary |
| **F3** | One-Click Copy to Clipboard | **Primary** | **Primary** |
| **F4** | Regenerate Password | **Primary** | Secondary |
| **F5** | Password Strength Indicator | Secondary | **Primary** |
| **F6** | Responsive & Accessible UI | Secondary | **Primary** |

**Legend:**
- **Primary** — This persona relies on this feature to complete their core task; it directly addresses their goals or pain points
- **Secondary** — This persona benefits from or uses this feature, but it is not their primary driver
- None — Feature is not relevant to this persona's workflow

---

## 5. Coverage Check

| PRD Element | Traced To Persona |
|---|---|
| Problem: convenience vs. security trade-off | PER-02 (defaults + strength indicator) |
| Problem: privacy concerns with online tools | PER-01 (zero network requests), PER-02 (no sign-up, clean UI) |
| Problem: configuration friction | PER-01 (F1, F2 precision control) |
| Problem: no instant feedback on strength | PER-02 (F5 as primary), PER-01 (F5 as validation) |
| Success metric: copy reliability across browsers | PER-01 (desktop), PER-02 (mobile Safari) |
| Success metric: accessibility baseline | PER-02 (primary), PER-01 (keyboard navigation) |
| Success metric: zero network requests | PER-01 (DevTools verification), PER-02 (implicit trust) |
| Success metric: page load < 1 second | PER-02 (mobile, low patience) |
| NFR-7: No analytics/tracking | PER-01 (explicitly verifies), PER-02 (implicitly depends on) |

---

*Related documents: PRD-PasswordGenerator.md · FRD-PasswordGenerator.md · UserStories-PasswordGenerator.md*
