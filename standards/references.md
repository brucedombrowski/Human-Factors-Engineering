# Human Factors Engineering and Design System References

Authoritative sources for HFE standards, accessibility guidelines, and design system best practices.

---

## Accessibility Standards

### WCAG 2.1: Web Content Accessibility Guidelines

**URL**: https://www.w3.org/TR/WCAG21/

The definitive standard for web accessibility from the W3C. This design system targets WCAG 2.1 Level AA compliance.

**Key Success Criteria**:
- 1.4.3 Contrast (Minimum) - 4.5:1 for normal text, 3:1 for large text
- 1.4.11 Non-text Contrast - 3:1 for UI components and graphical objects
- 1.4.1 Use of Color - Color not the only visual means of conveying information
- 2.4.7 Focus Visible - Keyboard focus indicator must be visible

### Section 508

**URL**: https://www.section508.gov/

US federal standard for accessible information and communication technology (ICT). Incorporates WCAG 2.0 Level AA by reference.

**Application**: Government projects and contractors must comply with Section 508.

### WAI-ARIA 1.2: Accessible Rich Internet Applications

**URL**: https://www.w3.org/TR/wai-aria-1.2/

Specification for roles, states, and properties that make web content and applications accessible to assistive technologies.

**Usage**: Apply ARIA labels, roles, and live regions to dynamic content (e.g., `role="alert"` for error messages).

---

## Government Design Systems

### US Web Design System (USWDS)

**URL**: https://designsystem.digital.gov/

Design system for US federal government websites. Emphasizes accessibility, mobile-first design, and plain language.

**Key Influences**:
- Accessible color palette with WCAG AA compliance
- Clear typography hierarchy
- Component patterns for forms, tables, alerts
- Government-appropriate visual language (professional, trustworthy)

**Rationale for Adoption**: USWDS informs our neutral color palette (Zinc scale), semantic color usage (error, warning, success, info), and emphasis on data-dense layouts.

---

## Industry Design Systems

### Apple Human Interface Guidelines (HIG)

**URL**: https://developer.apple.com/design/human-interface-guidelines/

Apple's comprehensive design principles for macOS, iOS, watchOS, and tvOS.

**Key Influences**:
- Visual hierarchy and clarity
- Use of white space for breathing room
- System fonts for performance and familiarity (San Francisco, SF Mono)
- Dark mode design (true black backgrounds for OLED efficiency)

**Rationale**: Prioritizes native system fonts (`-apple-system`) and clean, uncluttered layouts.

### Material Design 3

**URL**: https://m3.material.io/

Google's design system for Android and web applications.

**Key Influences**:
- Dynamic color theming
- Emphasis on accessibility (contrast, touch targets)
- Motion and interaction patterns

**Rationale**: Informs badge design (rounded corners, subtle shadows) and card-based layouts.

### Tailwind CSS Colors

**URL**: https://tailwindcss.com/docs/customizing-colors

Modern, hand-picked color palette with scientifically-balanced scales (50-950 for each hue).

**Key Influences**:
- Zinc neutral scale (gray with slight cool tint) for backgrounds and text
- Semantic colors: red (error), amber (warning), green (success), blue (info)
- Consistent lightness progression across shades

**Rationale**: Our design tokens directly use Tailwind's Zinc, Red, Amber, Green, and Blue scales.

### Radix Colors

**URL**: https://www.radix-ui.com/colors

Accessible-by-default color system with built-in contrast compliance.

**Key Influences**:
- Dark and light theme parity (automatic WCAG compliance)
- Translucent overlays for badges and highlights
- Semantic color scales optimized for UI (not print)

**Rationale**: Badge tokens use translucent backgrounds (dark theme) and solid pastels (light theme) inspired by Radix's approach.

### IBM Carbon Design System

**URL**: https://carbondesignsystem.com/

Enterprise-focused design system from IBM.

**Key Influences**:
- Dense data tables with compact row heights
- Monospace fonts for tabular data
- High-contrast borders for clarity

**Rationale**: Informs table design in csv-analyzer and ai-agents projects.

---

## Usability Research and Human Factors

### Nielsen Norman Group (NN/g)

**URL**: https://www.nngroup.com/

Leading authority on usability research and user experience.

**Key Articles**:
- "Top 10 Mistakes in Web Design" - https://www.nngroup.com/articles/top-10-mistakes-web-design/
- "F-Shaped Pattern for Reading Web Content" - https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/
- "Usability Heuristics for User Interface Design" - https://www.nngroup.com/articles/ten-usability-heuristics/

**Rationale**: Prioritize scannable content (bold headings, bullet lists), predictable navigation, and clear information hierarchy.

### NASA-STD-3001: Space Flight Human-System Standard

**URL**: https://www.nasa.gov/reference/nasa-std-3001/

NASA's human factors engineering standard for crewed space systems.

**Key Volumes**:
- Volume 1: Crew Health
- Volume 2: Human Factors, Habitability, and Environmental Health

**Key Influences**:
- Rigorous documentation of design rationale
- Error prevention through clear visual cues
- High-contrast displays for readability in challenging environments

**Rationale**: Government compliance work demands similar rigor to space systems (high stakes, audit trails, formal verification). Adopt NASA's emphasis on clarity, precision, and traceability.

### MIL-STD-1472: Human Engineering

**URL**: https://quicksearch.dla.mil/qsDocDetails.aspx?ident_number=35649

US Department of Defense standard for human engineering design criteria.

**Key Topics**:
- Display design (contrast, font size, color coding)
- Control design (button size, spacing, feedback)
- Anthropometry (sizing for user populations)

**Rationale**: Informs minimum touch target sizes (44x44px), keyboard accessibility, and high-contrast focus indicators.

---

## Technical Standards

### CSS Color Module Level 4

**URL**: https://www.w3.org/TR/css-color-4/

W3C specification for color representation in CSS, including custom properties (CSS variables).

**Usage**: Our design tokens use CSS custom properties (`--token-name`) for theme switching.

### Semantic Versioning (SemVer)

**URL**: https://semver.org/

Versioning convention for software releases (MAJOR.MINOR.PATCH).

**Usage**: This design system uses SemVer. Breaking changes (e.g., renaming tokens) trigger MAJOR version bump.

### Keep a Changelog

**URL**: https://keepachangelog.com/

Standard format for changelog documentation.

**Usage**: Track design token changes in CHANGELOG.md.

---

## Color Science and Contrast Tools

### WebAIM Contrast Checker

**URL**: https://webaim.org/resources/contrastchecker/

Real-time contrast ratio calculator for WCAG compliance.

**Usage**: Verify all text/background combinations meet 4.5:1 (AA) or 7:1 (AAA).

### Accessible Colors

**URL**: https://accessible-colors.com/

Tool to automatically adjust colors to meet WCAG contrast requirements.

**Usage**: When creating new semantic colors, use this tool to find accessible alternatives.

### Colorable

**URL**: https://colorable.jxnblk.com/

Matrix view of contrast ratios for entire color palettes.

**Usage**: Test full palette for WCAG compliance across all combinations.

---

## Screen Reader Testing

### NVDA (NonVisual Desktop Access)

**URL**: https://www.nvaccess.org/

Free, open-source screen reader for Windows.

**Usage**: Test keyboard navigation and ARIA label announcements.

### VoiceOver

**URL**: https://www.apple.com/accessibility/voiceover/

Built-in screen reader for macOS and iOS.

**Usage**: Test on macOS (Cmd+F5 to enable) and iOS (Settings > Accessibility > VoiceOver).

### JAWS (Job Access With Speech)

**URL**: https://www.freedomscientific.com/products/software/jaws/

Industry-standard screen reader for Windows (commercial).

**Usage**: Test for enterprise/government environments where JAWS is prevalent.

---

## Browser Testing Tools

### axe DevTools

**URL**: https://www.deque.com/axe/devtools/

Browser extension for automated accessibility testing.

**Usage**: Run on every page to catch WCAG violations (contrast, ARIA, keyboard navigation).

### Lighthouse

**URL**: https://developers.google.com/web/tools/lighthouse

Chrome DevTools built-in auditing tool (performance, accessibility, SEO).

**Usage**: Generate accessibility score and detailed report.

### WAVE Browser Extension

**URL**: https://wave.webaim.org/extension/

WebAIM's accessibility evaluation tool.

**Usage**: Visual feedback on accessibility issues (contrast, headings, ARIA).

---

## Typography and Readability

### Butterick's Practical Typography

**URL**: https://practicaltypography.com/

Comprehensive guide to professional typography.

**Key Principles**:
- Line length: 45-90 characters per line
- Line spacing: 120-145% of point size (our default: 150%)
- Font size: 10-12pt for print, 15-25px for web (our default: 13.6px / 0.85rem)

**Rationale**: Compact font sizes (0.85rem base) acceptable for data-dense applications (tables, dashboards), but maintain generous line height (1.5) for readability.

---

## Government Compliance Resources

### NIST Special Publications

**URL**: https://csrc.nist.gov/publications/sp

National Institute of Standards and Technology publications on information security.

**Relevant Publications**:
- SP 800-53: Security and Privacy Controls
- SP 800-132: Recommendation for Password-Based Key Derivation
- SP 800-171: Protecting Controlled Unclassified Information (CUI)

**Usage**: Government compliance projects (SendCUIEmail, LaTeX/Decisions) must cite these standards.

### 32 CFR Part 2002: Controlled Unclassified Information (CUI)

**URL**: https://www.ecfr.gov/current/title-32/subtitle-B/chapter-XX/part-2002

Federal regulation governing CUI markings and safeguarding.

**Usage**: CUI banner styling (`--cui-bg`, `--cui-fg`) aligns with CUI marking requirements (purple banner, white text).

---

## Design Token Specifications

### Design Tokens Community Group

**URL**: https://www.w3.org/community/design-tokens/

W3C community group defining standard format for design tokens.

**Spec**: https://design-tokens.github.io/community-group/format/

**Rationale**: CSS custom properties (our current implementation) may evolve to JSON-based token format for cross-platform compatibility.

---

## Changelog and Version History

Track design system changes using:

- **Semantic Versioning**: https://semver.org/
- **Keep a Changelog**: https://keepachangelog.com/
- **Conventional Commits**: https://www.conventionalcommits.org/

---

**Maintained by**: Bruce Dombrowski
**Last Updated**: 2026-02-11
