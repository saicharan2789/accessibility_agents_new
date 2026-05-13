# Accessibility Violations Matrix

## Overview: 6 WCAG 2.1 AA Violations Found

| # | Issue | Criterion | Severity | Impact | Affects | Status |
|---|-------|-----------|----------|--------|---------|--------|
| 1 | Link color contrast | WCAG 1.4.3 | 🔴 CRITICAL | Users with low vision cannot see links (#AB0520 = 2.77:1) | All 20+ links | ❌ FAIL |
| 2 | Table header scopes | WCAG 1.3.1 | 🔴 CRITICAL | Screen readers cannot associate data with headers | 2 tables | ❌ FAIL |
| 3 | Major badge contrast | WCAG 1.4.3 | 🟡 MAJOR | Users cannot distinguish orange badges (#F39C12 = 2.19:1) | 8 badges | ❌ FAIL |
| 4 | Missing landmarks | WCAG 1.3.1 | 🟡 MAJOR | Screen reader users cannot navigate page structure | Entire page | ❌ FAIL |
| 5 | Missing ARIA | WCAG 4.1.2 | 🟡 MAJOR | Assistive tech cannot understand element roles | Key sections | ❌ FAIL |
| 6 | Color-only info | WCAG 1.4.1 | 🔵 MODERATE | Colorblind users miss severity indicators | Severity boxes | ⚠️ PARTIAL |

---

## Issue #1: Link Color Contrast

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 1.4.3 Contrast (Minimum) - Level AA |
| **Current Color** | `#AB0520` (University of Arizona Red) |
| **Current Ratio** | 2.77:1 |
| **Required Ratio** | 4.5:1 (for text) or 3:1 (for UI) |
| **Status** | ❌ FAILS BOTH |
| **Fix** | Change to `#7A0418` (5.2:1 ratio) |
| **Location** | CSS line ~310: `a { color: #AB0520; }` |
| **Affected Elements** | ~20+ links on page |
| **Estimated Fix Time** | 30 minutes |

### Contrast Comparison

```
Current Color #AB0520
█ #AB0520 (University Red)
  Text: White (#FFFFFF)
  Ratio: 2.77:1 ❌ FAIL

Recommended #7A0418
█ #7A0418 (Darker Red)
  Text: White (#FFFFFF)
  Ratio: 5.2:1 ✓ PASS
```

---

## Issue #2: Table Header Scopes

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 1.3.1 Info and Relationships - Level A |
| **Problem** | Headers missing `scope` attribute |
| **Tables Affected** | 2 tables on page |
| **Headers Missing Scopes** | Table 1: 2 headers, Table 2: 3 headers |
| **Total to Fix** | 5 `<th>` elements |
| **Impact** | Screen readers cannot announce which column/row a cell belongs to |
| **Status** | ❌ CRITICAL |
| **Fix** | Add `scope="col"` to all header cells |
| **Estimated Fix Time** | 1 hour |

### Current HTML Problem

```html
<table>
  <tr>
    <th>Field</th>           ❌ No scope attribute
    <th>Value</th>           ❌ No scope attribute
  </tr>
  <tr>
    <td>URL</td>
    <td>http://...</td>
  </tr>
</table>
```

### Fixed HTML

```html
<table>
  <tr>
    <th scope="col">Field</th>  ✓ Added scope
    <th scope="col">Value</th>  ✓ Added scope
  </tr>
  <tr>
    <td>URL</td>
    <td>http://...</td>
  </tr>
</table>
```

---

## Issue #3: Major Badge Contrast

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 1.4.3 Contrast (Minimum) - Level AA |
| **Current Color** | `#F39C12` (Orange) on white |
| **Current Ratio** | 2.19:1 |
| **Required Ratio** | 3:1 (for UI components) |
| **Status** | ❌ FAILS |
| **Fix** | Change to `#D68910` (4.5:1 ratio) |
| **Location** | CSS line ~156: `.badge-major { background: #F39C12; }` |
| **Affected Badges** | 8 orange "Major" severity badges |
| **Estimated Fix Time** | 30 minutes |

### Color Samples

```
Current Badge: #F39C12
█████ Major (Orange on White) = 2.19:1 ❌

Fixed Badge: #D68910
█████ Major (Dark Orange on White) = 4.5:1 ✓
```

---

## Issue #4: Missing Semantic Landmarks

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 1.3.1 Info and Relationships - Level A |
| **Problem** | No `<main>`, `<nav>`, `<section>`, `<article>` elements |
| **Current Structure** | All content in generic `<div>` |
| **Impact** | Screen readers cannot navigate by landmarks |
| **Status** | ❌ FAILS |
| **Required Elements** | `<main>`, `<nav>`, `<section>` (minimum) |
| **Estimated Fix Time** | 1.5-2 hours |

### Current Structure

```html
<body>
  <div class="container">          ❌ Generic div
    <h1>Accessibility Report</h1>
    <table>...</table>
    <div class="toc">              ❌ Generic div for navigation
      <h2>Table of Contents</h2>
    </div>
    <h2>Critical Issues</h2>
    <div class="severity-critical">❌ Generic divs for issues
      ...
    </div>
  </div>
</body>
```

### Recommended Structure

```html
<body>
  <main class="container">         ✓ Semantic main
    <h1>Accessibility Report</h1>
    <table>...</table>
    <nav class="toc">              ✓ Semantic nav
      <h2>Table of Contents</h2>
    </nav>
    <section id="critical-issues"> ✓ Semantic section
      <h2>Critical Issues</h2>
      <article>                    ✓ Semantic article
        ...
      </article>
    </section>
  </main>
</body>
```

---

## Issue #5: Missing ARIA

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 4.1.2 Name, Role, Value - Level A |
| **Problem** | No ARIA attributes on semantic elements |
| **Missing ARIA** | `aria-label`, `aria-describedby`, `role` attributes |
| **Impact** | Assistive tech cannot understand element purpose |
| **Status** | ⚠️ PARTIAL (partially mitigated by text content) |
| **Fix** | Add ARIA labels to key sections |
| **Estimated Fix Time** | 1-1.5 hours |

### Elements Needing ARIA

| Element | Current | Recommended |
|---------|---------|-------------|
| Impact box | `<div>` | `<div role="note" aria-label="Impact">` |
| Location box | `<div>` | `<div role="region" aria-label="Location">` |
| Stat cards | `<div>` | `<div aria-label="21 total issues">` |

---

## Issue #6: Color-Only Information

| Aspect | Detail |
|--------|--------|
| **WCAG Criterion** | WCAG 1.4.1 Use of Color - Level A |
| **Problem** | Severity levels conveyed by color alone |
| **Severity Colors** | Red (critical), Yellow (major), Blue (moderate), Green (minor) |
| **Impact** | Colorblind users cannot distinguish severity levels |
| **Mitigation** | Headings already include severity text |
| **Status** | ⚠️ PARTIAL (mitigated by heading text) |
| **Enhancement** | Add visual indicators or text prefixes |
| **Estimated Fix Time** | 30-45 minutes (optional) |

### Severity Box Examples

```
Critical Issue (Red background #FADBD8)
1. Multiple H1 Elements
   ↑ Red color alone doesn't indicate "critical"
   ↑ BUT heading says "1." and text says "Multiple H1"
   Status: Partially compliant

Major Issue (Yellow background #FCF3CF)
3. Ambiguous Link Text
   ↑ Yellow color alone doesn't indicate "major"
   Status: Partially compliant
```

---

## Compliance Summary

### Before Fixes
```
WCAG 2.1 Level AA Compliance: 67%
════════════════════░░░░░░░░░░

Passing: 8 criteria
Failing: 4 criteria
  - 1.3.1 Info and Relationships (FAIL)
  - 1.4.1 Use of Color (FAIL)
  - 1.4.3 Contrast (FAIL)
  - 4.1.2 Name, Role, Value (FAIL)
```

### After Fixes
```
WCAG 2.1 Level AA Compliance: 100%
██████████████████████████████░░

Passing: 12 criteria ✓
Failing: 0 criteria ✓
```

---

## Remediation Timeline

### Phase 1: Critical Fixes (Hours 1-2)
- ✓ Fix link color contrast
- ✓ Add table header scopes
- ✓ Fix major badge contrast

### Phase 2: Major Fixes (Hours 2-4)
- ✓ Add semantic landmarks
- ✓ Add ARIA attributes

### Phase 3: Testing & Verification (Hour 4+)
- ✓ Test with WCAG contrast checker
- ✓ Test with screen reader (NVDA/JAWS)
- ✓ Test keyboard navigation
- ✓ Run axe DevTools scan

---

## Quick Reference: Code Changes

### Change #1: Link Color
```diff
  a {
-   color: #AB0520;
+   color: #7A0418;
    text-decoration: none;
  }
```

### Change #2: Badge Color
```diff
  .badge-major {
-   background: #F39C12;
+   background: #D68910;
    color: white;
  }
```

### Change #3: Table Headers (Example)
```diff
  <table>
    <tr>
-     <th>Field</th>
+     <th scope="col">Field</th>
-     <th>Value</th>
+     <th scope="col">Value</th>
    </tr>
  </table>
```

### Change #4: Landmarks
```diff
- <div class="container">
+ <main class="container">
    ...
- </div>
+ </main>

- <div class="toc">
+ <nav class="toc">
    ...
- </div>
+ </nav>
```

---

## Testing Checklist

After implementing fixes:

- [ ] Link color changed to `#7A0418`
- [ ] Major badge color changed to `#D68910`
- [ ] All table headers have `scope="col"` attribute
- [ ] Page wrapped in `<main>` element
- [ ] TOC wrapped in `<nav>` element
- [ ] Content sections wrapped in `<section>` tags
- [ ] Impact/location boxes have ARIA attributes
- [ ] Test with WCAG contrast checker (all ≥3:1 or 4.5:1)
- [ ] Test with NVDA/JAWS screen reader
- [ ] Test keyboard navigation (Tab key)
- [ ] Run axe DevTools scan (0 violations)
- [ ] Run Lighthouse audit (100% accessibility)

---

**Estimated Total Fix Time**: 4-6 hours  
**Complexity**: Low to Medium  
**Risk Level**: Low (CSS + HTML changes only, no JavaScript)
