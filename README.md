# Human Factors Engineering Design System

**Authoritative design system for all brucedombrowski projects**

This repository defines the shared Human Factors Engineering (HFE) standards, design tokens, color palettes, typography scales, and accessibility compliance guidelines used across all brucedombrowski repositories.

## Purpose

Establish a single source of truth for UI/UX design decisions to ensure:

- **Consistency**: All projects share the same visual language
- **Accessibility**: WCAG 2.1 AA compliance minimum across all interfaces
- **Maintainability**: Update design tokens once, propagate everywhere
- **Quality**: Evidence-based design decisions grounded in HFE research

## Scope

This design system covers:

- **Color Palette**: Dark and light theme design tokens (Tailwind Zinc + semantic colors)
- **Typography**: Font stacks, size scales, line heights
- **Accessibility**: WCAG 2.1 AA compliance checklist and contrast requirements
- **Component Patterns**: Reusable UI patterns (tables, badges, banners, cards)
- **Standards References**: Links to authoritative HFE and design resources

## Referenced By

Current projects using this design system:

- [csv-analyzer](https://github.com/brucedombrowski/csv-analyzer) - CSV validation and analysis tool
- [ai-agents](https://github.com/brucedombrowski/ai-agents) - Multi-agent AI workflows
- Future projects

## Design Philosophy

This design system draws from multiple authoritative sources:

- **WCAG 2.1 AA**: Web Content Accessibility Guidelines (W3C)
- **Section 508**: US federal accessibility standard
- **USWDS**: US Web Design System (government digital services)
- **Apple HIG**: Apple Human Interface Guidelines (visual clarity, hierarchy)
- **Tailwind Colors**: Modern, scientifically-balanced color scales
- **Radix Colors**: Accessible-by-default color system
- **NASA-STD-3001**: Human factors engineering for space systems (rigor and precision)

### Core Principles

1. **Accessibility First**: Every design decision must meet WCAG 2.1 AA minimum (4.5:1 text contrast, 3:1 UI contrast)
2. **Semantic Color**: Color reinforces meaning but is never the only indicator
3. **Progressive Enhancement**: System works in light and dark modes
4. **Data Density**: Optimized for information-rich applications (tables, reports, dashboards)
5. **System Fonts**: Use platform-native fonts for performance and familiarity

## Usage

### In HTML/CSS Projects

Import design tokens in your stylesheet:

```html
<link rel="stylesheet" href="path/to/design-tokens/colors.css">
<link rel="stylesheet" href="path/to/design-tokens/typography.css">
```

Reference variables:

```css
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-sans);
  font-size: var(--text-base);
}
```

### Theme Switching

Toggle light theme by setting `data-theme="light"` on root element:

```javascript
document.documentElement.setAttribute('data-theme', 'light');
```

### AI Agent Integration

When generating HTML/CSS output, AI agents must:

1. Reference this repository's design tokens (never hardcode colors)
2. Verify WCAG contrast compliance using `standards/wcag-checklist.md`
3. Follow semantic color assignments (`--err`, `--warn`, `--ok`, `--info`)
4. Use the typography scale for all text sizing

See `CLAUDE.md` for detailed agent instructions.

## Repository Structure

```
Human-Factors-Engineering/
├── README.md                      # This file
├── CLAUDE.md                      # AI agent instructions
├── design-tokens/
│   ├── colors.css                # Color palette (dark/light themes)
│   └── typography.css            # Font stacks and size scales
├── standards/
│   ├── wcag-checklist.md         # WCAG 2.1 AA compliance checklist
│   └── references.md             # HFE and design system references
└── docs/
    └── color-palette.md          # Detailed color documentation
```

## Contributing

Changes to this design system affect all downstream projects. Before modifying:

1. Verify WCAG compliance (use tools like WebAIM Contrast Checker)
2. Test in both dark and light modes
3. Document rationale for changes
4. Update downstream projects if breaking changes occur

## Standards Compliance

- **WCAG 2.1 Level AA**: All color combinations meet minimum contrast ratios
- **Section 508**: Keyboard navigation, screen reader compatibility
- **Semantic HTML**: Proper use of heading hierarchy, landmarks, ARIA labels

## License

Public domain. Use freely across all projects.

## Author

Bruce Dombrowski
GitHub: [@brucedombrowski](https://github.com/brucedombrowski)

---

**Version**: 1.0.0
**Last Updated**: 2026-02-11
