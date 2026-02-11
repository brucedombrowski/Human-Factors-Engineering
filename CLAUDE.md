# AI Agent Instructions: Human Factors Engineering Design System

This repository defines the **authoritative design tokens and HFE standards** for all brucedombrowski projects. All AI agents generating HTML, CSS, or UI code must conform to these standards.

## Core Directive

**Do not hardcode colors, fonts, or dimensions in downstream projects.**
All styling must reference the design tokens defined in this repository.

## Design Token Usage

### Required Imports

All generated HTML must include:

```html
<link rel="stylesheet" href="https://raw.githubusercontent.com/brucedombrowski/Human-Factors-Engineering/main/design-tokens/colors.css">
<link rel="stylesheet" href="https://raw.githubusercontent.com/brucedombrowski/Human-Factors-Engineering/main/design-tokens/typography.css">
```

Or reference local copies in project repositories.

### Correct Usage

```css
/* CORRECT: Use design tokens */
body {
  background: var(--bg);
  color: var(--text);
  font-size: var(--text-base);
}

.error-message {
  color: var(--err);
}

.badge-duplicate {
  background: var(--badge-dup-bg);
  color: var(--badge-dup-fg);
}
```

```css
/* INCORRECT: Hardcoded values */
body {
  background: #0a0a0a;  /* NO - use var(--bg) */
  color: #fafafa;       /* NO - use var(--text) */
  font-size: 14px;      /* NO - use var(--text-base) */
}
```

## Accessibility Requirements

### WCAG 2.1 Level AA Compliance (Minimum)

All generated UI must meet:

- **1.4.3 Contrast (Minimum)**: 4.5:1 for normal text, 3:1 for large text
- **1.4.11 Non-text Contrast**: 3:1 for UI components and graphical objects
- **1.4.1 Use of Color**: Do not use color alone to convey information
- **2.4.7 Focus Visible**: Keyboard focus indicator must be visible

### Verification

Before delivering UI code:

1. Check contrast ratios using design tokens from `design-tokens/colors.css`
2. Verify against checklist in `standards/wcag-checklist.md`
3. Ensure semantic HTML (proper heading hierarchy, ARIA labels)
4. Test keyboard navigation (tab order, focus states)

## Semantic Color Guidelines

Use semantic color tokens for meaning:

| Token | Purpose | Example Use Cases |
|-------|---------|-------------------|
| `--err` | Errors, destructive actions | Validation errors, delete warnings |
| `--warn` | Warnings, caution | Missing data, pending reviews |
| `--ok` | Success, safe actions | Completed tasks, valid data |
| `--info` | Informational, neutral | Help text, metadata |

**Do not use color alone**: Always pair color with text, icons, or patterns.

## Typography Standards

Use the typography scale from `design-tokens/typography.css`:

- `--text-xs`: Small labels, metadata (0.7rem)
- `--text-sm`: Secondary text, captions (0.8rem)
- `--text-base`: Body text, table cells (0.85rem)
- `--text-md`: Emphasized body text (0.9rem)
- `--text-lg`: Subheadings (1.0rem)
- `--text-xl`: Section headings (1.15rem)
- `--text-2xl`: Page titles (1.5rem)

Use system font stack: `var(--font-sans)` for UI, `var(--font-mono)` for code.

## Badge Components

For status badges, use the 12 badge token pairs:

```html
<span class="badge badge-duplicate">Duplicate</span>
```

```css
.badge-duplicate {
  background: var(--badge-dup-bg);
  color: var(--badge-dup-fg);
  padding: 0.15rem 0.5rem;
  border-radius: 0.25rem;
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
}
```

Available badge types: `dup`, `coll`, `tbd`, `ok`, `unused`, `delete`, `reviewed`, `undef`, `info`, `warn`, `err`, `range`.

## Theme Support

Design tokens support dark (default) and light themes. Light theme activates via:

```html
<html data-theme="light">
```

**Your generated code must work in both themes** without modification. Test by toggling `data-theme`.

## Row Highlighting

For table row states, use:

- `--row-dup`: Duplicate entries
- `--row-collision`: Conflicts or collisions
- `--row-delete`: Marked for deletion
- `--row-tbd`: To be determined / under review
- `--row-reviewed`: Reviewed and approved
- `--row-undef`: Undefined or unknown state

Apply as background on `<tr>` elements:

```css
tr.state-duplicate {
  background: var(--row-dup);
}
```

## CUI Banner

For Controlled Unclassified Information (CUI) banners:

```html
<div class="cui-banner">CONTROLLED UNCLASSIFIED INFORMATION</div>
```

```css
.cui-banner {
  background: var(--cui-bg);  /* #502b85 purple */
  color: var(--cui-fg);       /* white */
  text-align: center;
  padding: 0.5rem;
  font-weight: 700;
  text-transform: uppercase;
}
```

## Links

Use link tokens for hyperlinks:

```css
a {
  color: var(--link);
  text-decoration: none;
}

a:hover {
  color: var(--link-hover);
  text-decoration: underline;
}
```

## Change Propagation

**Important**: Changes to this repository's design tokens affect all downstream projects.

If you modify design tokens:

1. Document the change in this repo's commit message
2. Verify WCAG compliance
3. Test in dark and light themes
4. Create GitHub issues in affected projects (csv-analyzer, ai-agents, etc.) to notify of breaking changes
5. Update downstream stylesheets if design token names change

## Rationale for Token-Based Design

**Why not hardcode colors?**

1. **Consistency**: Single source of truth ensures visual coherence
2. **Maintainability**: Change once, propagate everywhere
3. **Accessibility**: Centralized contrast verification
4. **Theming**: Instant light/dark mode support
5. **Auditability**: Design decisions documented and version-controlled

## References

For design decisions, consult:

- `standards/wcag-checklist.md` - WCAG 2.1 AA compliance
- `standards/references.md` - Authoritative HFE sources
- `docs/color-palette.md` - Color rationale and contrast ratios

## Enforcement

All generated UI code will be reviewed for:

1. Use of design tokens (no hardcoded colors/fonts)
2. WCAG 2.1 AA compliance
3. Semantic color usage
4. Theme compatibility (dark and light)

Non-compliant code will be rejected and must be regenerated using design tokens.

---

**Questions?** Consult `standards/references.md` or create a GitHub issue.
