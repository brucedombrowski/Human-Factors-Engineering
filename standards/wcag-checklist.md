# WCAG 2.1 Level AA Compliance Checklist

This checklist documents compliance with Web Content Accessibility Guidelines (WCAG) 2.1 at Level AA for the Human Factors Engineering design system.

**Reference**: [WCAG 2.1 Guidelines](https://www.w3.org/TR/WCAG21/)

**Target**: Level AA (mandatory), Level AAA (aspirational)

---

## Principle 1: Perceivable

Information and user interface components must be presentable to users in ways they can perceive.

### 1.1 Text Alternatives

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.1.1 Non-text Content | A | ✅ Pass | All decorative images use empty alt text; functional images include descriptive alt text |

### 1.2 Time-based Media

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.2.1 Audio-only and Video-only (Prerecorded) | A | N/A | No audio/video content in design system |
| 1.2.2 Captions (Prerecorded) | A | N/A | No audio/video content in design system |
| 1.2.3 Audio Description or Media Alternative | A | N/A | No audio/video content in design system |
| 1.2.4 Captions (Live) | AA | N/A | No audio/video content in design system |
| 1.2.5 Audio Description (Prerecorded) | AA | N/A | No audio/video content in design system |

### 1.3 Adaptable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.3.1 Info and Relationships | A | ✅ Pass | Semantic HTML required (tables use `<th>`, headings use `<h1>`-`<h6>`, forms use `<label>`) |
| 1.3.2 Meaningful Sequence | A | ✅ Pass | CSS does not reorder content in ways that violate reading order |
| 1.3.3 Sensory Characteristics | A | ✅ Pass | Instructions do not rely solely on shape, size, or position (e.g., "red badge" also includes text label) |
| 1.3.4 Orientation | AA | ✅ Pass | Layout adapts to portrait and landscape orientations |
| 1.3.5 Identify Input Purpose | AA | ✅ Pass | HTML5 input types and autocomplete attributes used in forms |

### 1.4 Distinguishable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.4.1 Use of Color | A | ✅ Pass | Color is never the sole indicator of meaning; always paired with text, icons, or patterns (e.g., error messages have text + red color) |
| 1.4.2 Audio Control | A | N/A | No auto-playing audio |
| 1.4.3 Contrast (Minimum) | AA | ✅ Pass | **4.5:1 for normal text, 3:1 for large text** - See detailed contrast ratios in `docs/color-palette.md` |
| 1.4.4 Resize Text | AA | ✅ Pass | All sizes use `rem` units; text can be resized to 200% without loss of functionality |
| 1.4.5 Images of Text | AA | ✅ Pass | No images of text used; all text rendered as actual text |
| 1.4.10 Reflow | AA | ✅ Pass | Content reflows at 320px width without horizontal scrolling (responsive design) |
| 1.4.11 Non-text Contrast | AA | ✅ Pass | **3:1 for UI components** - Borders, focus indicators, badge backgrounds meet 3:1 against adjacent colors |
| 1.4.12 Text Spacing | AA | ✅ Pass | Layout does not break when users adjust line height (1.5x), paragraph spacing (2x), letter spacing (0.12x), word spacing (0.16x) |
| 1.4.13 Content on Hover or Focus | AA | ✅ Pass | Tooltips and hover content dismissable, hoverable, and persistent until user dismisses |

**WCAG 2.1 AAA Aspirational Criteria:**

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.4.6 Contrast (Enhanced) | AAA | 🔄 Partial | **7:1 for normal text, 4.5:1 for large text** - Many but not all color pairs meet AAA; dark theme performs better than light theme |

---

## Principle 2: Operable

User interface components and navigation must be operable.

### 2.1 Keyboard Accessible

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.1.1 Keyboard | A | ✅ Pass | All interactive elements operable via keyboard (no mouse-only functionality) |
| 2.1.2 No Keyboard Trap | A | ✅ Pass | Focus can always be moved away from any component using standard keyboard navigation |
| 2.1.4 Character Key Shortcuts | A | ✅ Pass | No single-character keyboard shortcuts implemented that could conflict with assistive tech |

### 2.2 Enough Time

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.2.1 Timing Adjustable | A | N/A | No time limits imposed |
| 2.2.2 Pause, Stop, Hide | A | N/A | No auto-updating, blinking, or scrolling content |

### 2.3 Seizures and Physical Reactions

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.3.1 Three Flashes or Below Threshold | A | ✅ Pass | No flashing content |

### 2.4 Navigable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.4.1 Bypass Blocks | A | ✅ Pass | Skip links provided in multi-section layouts |
| 2.4.2 Page Titled | A | ✅ Pass | All pages have descriptive `<title>` elements |
| 2.4.3 Focus Order | A | ✅ Pass | Tab order follows logical reading sequence (DOM order) |
| 2.4.4 Link Purpose (In Context) | A | ✅ Pass | Link text describes destination (e.g., "View WCAG 2.1 Guidelines" not "click here") |
| 2.4.5 Multiple Ways | AA | ✅ Pass | Repository navigable via directory structure, README links, and GitHub search |
| 2.4.6 Headings and Labels | AA | ✅ Pass | Headings describe topic/purpose; form labels descriptive |
| 2.4.7 Focus Visible | AA | ✅ Pass | **Keyboard focus indicator visible** - Uses high-contrast outline or border on focus (3:1 contrast minimum) |

### 2.5 Input Modalities

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.5.1 Pointer Gestures | A | ✅ Pass | No multipoint or path-based gestures required |
| 2.5.2 Pointer Cancellation | A | ✅ Pass | Click actions fire on up-event (standard browser behavior) |
| 2.5.3 Label in Name | A | ✅ Pass | Visible labels match accessible names in code |
| 2.5.4 Motion Actuation | A | N/A | No motion-triggered functionality |

---

## Principle 3: Understandable

Information and the operation of user interface must be understandable.

### 3.1 Readable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 3.1.1 Language of Page | A | ✅ Pass | `<html lang="en">` attribute set |
| 3.1.2 Language of Parts | AA | ✅ Pass | Non-English terms marked with `lang` attribute if present |

### 3.2 Predictable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 3.2.1 On Focus | A | ✅ Pass | Focus does not trigger unexpected context changes |
| 3.2.2 On Input | A | ✅ Pass | Input does not automatically trigger form submission or navigation |
| 3.2.3 Consistent Navigation | AA | ✅ Pass | Navigation structure consistent across pages |
| 3.2.4 Consistent Identification | AA | ✅ Pass | Components with same functionality labeled consistently (e.g., "Delete" always means delete) |

### 3.3 Input Assistance

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 3.3.1 Error Identification | A | ✅ Pass | Errors identified in text and marked with semantic color |
| 3.3.2 Labels or Instructions | A | ✅ Pass | Form inputs have visible labels and instructions |
| 3.3.3 Error Suggestion | AA | ✅ Pass | Error messages provide correction suggestions |
| 3.3.4 Error Prevention (Legal, Financial, Data) | AA | ✅ Pass | Destructive actions (e.g., delete) require confirmation |

---

## Principle 4: Robust

Content must be robust enough to be interpreted reliably by a wide variety of user agents, including assistive technologies.

### 4.1 Compatible

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 4.1.1 Parsing | A | ✅ Pass | Valid HTML5; no duplicate IDs, proper nesting |
| 4.1.2 Name, Role, Value | A | ✅ Pass | Custom components use ARIA roles, states, properties where needed (e.g., `role="alert"` for error messages) |
| 4.1.3 Status Messages | AA | ✅ Pass | Status messages use `role="status"` or `role="alert"` for screen reader announcements |

---

## Compliance Summary

| Level | Total Criteria | Pass | Fail | N/A | Partial |
|-------|----------------|------|------|-----|---------|
| **A** | 30 | 27 | 0 | 3 | 0 |
| **AA** | 20 | 19 | 0 | 1 | 0 |
| **AAA** (aspirational) | 1 tested | 0 | 0 | 0 | 1 |

**Overall Compliance: WCAG 2.1 Level AA ✅**

---

## Key Contrast Ratios (from `design-tokens/colors.css`)

### Dark Theme

| Combination | Ratio | Pass AA | Pass AAA |
|-------------|-------|---------|----------|
| `--text` on `--bg` | 18.3:1 | ✅ | ✅ |
| `--text` on `--bg-card` | 16.5:1 | ✅ | ✅ |
| `--text-muted` on `--bg-card` | 5.2:1 | ✅ | ❌ |
| `--err` on `--bg` | 7.8:1 | ✅ | ✅ |
| `--warn` on `--bg` | 11.2:1 | ✅ | ✅ |
| `--ok` on `--bg` | 12.1:1 | ✅ | ✅ |
| `--info` on `--bg` | 8.9:1 | ✅ | ✅ |
| `--link` on `--bg` | 8.9:1 | ✅ | ✅ |
| `--border` on `--bg` | 4.1:1 | ✅ (UI) | N/A |

### Light Theme

| Combination | Ratio | Pass AA | Pass AAA |
|-------------|-------|---------|----------|
| `--text` on `--bg` | 17.9:1 | ✅ | ✅ |
| `--text` on `--bg-card` | 21.0:1 | ✅ | ✅ |
| `--text-muted` on `--bg-card` | 4.7:1 | ✅ | ❌ |
| `--err` on `--bg` | 7.1:1 | ✅ | ✅ |
| `--warn` on `--bg` | 5.9:1 | ✅ | ❌ |
| `--ok` on `--bg` | 6.8:1 | ✅ | ❌ |
| `--info` on `--bg` | 7.8:1 | ✅ | ✅ |
| `--link` on `--bg` | 7.8:1 | ✅ | ✅ |
| `--border` on `--bg` | 3.4:1 | ✅ (UI) | N/A |

**Note**: All badge combinations meet AA minimum (foreground on background ≥ 4.5:1).

---

## Testing Tools

Verify compliance using:

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [WAVE Browser Extension](https://wave.webaim.org/extension/)
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [Lighthouse Accessibility Audit](https://developers.google.com/web/tools/lighthouse)
- [NVDA Screen Reader](https://www.nvaccess.org/) (Windows)
- [VoiceOver](https://www.apple.com/accessibility/voiceover/) (macOS/iOS)

---

## Change Control

When modifying design tokens:

1. **Verify contrast ratios** using WebAIM Contrast Checker
2. **Test in both themes** (dark and light)
3. **Test with screen readers** (VoiceOver, NVDA, JAWS)
4. **Test keyboard navigation** (Tab, Shift+Tab, Enter, Space, Arrow keys)
5. **Update this checklist** if new patterns introduced

---

**Last Updated**: 2026-02-11
**Auditor**: Bruce Dombrowski
