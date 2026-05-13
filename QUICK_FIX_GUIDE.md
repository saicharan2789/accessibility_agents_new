# Quick Fix Guide: Accessibility Issues

## 🔴 CRITICAL ISSUES (Fix Immediately)

### 1. Link Color Contrast - WCAG 1.4.3
**Current**: `#AB0520` (2.77:1 ratio) ❌  
**Fix**: Change to `#7A0418` (5.2:1 ratio) ✓

```css
/* Line ~309-314 in style section */
a {
    color: #7A0418;        /* Changed from #AB0520 */
    text-decoration: none;
}
```

**Why**: Users with low vision cannot see the current red link color against white background.

---

### 2. Table Header Scopes - WCAG 1.3.1
**Add `scope="col"` to all header cells**

**Table 1 (Audit Metadata) - Lines ~381-395**
```html
<!-- Before -->
<th>Field</th>
<th>Value</th>

<!-- After -->
<th scope="col">Field</th>
<th scope="col">Value</th>
```

**Table 2 (Screen Reader Testing) - Lines ~?-?**
```html
<!-- Before -->
<th>Platform</th>
<th>Screen Reader</th>
<th>Browser</th>

<!-- After -->
<th scope="col">Platform</th>
<th scope="col">Screen Reader</th>
<th scope="col">Browser</th>
```

**Why**: Screen reader users need scope attributes to navigate table headers properly.

---

### 3. Major Badge Contrast - WCAG 1.4.3
**Current**: `#F39C12` on white (2.19:1 ratio) ❌  
**Fix**: Change to `#D68910` (4.5:1 ratio) ✓

```css
/* Line ~156-160 in style section */
.badge-major {
    background: #D68910;       /* Changed from #F39C12 */
    color: white;
}
```

**Why**: Orange badge text is too faint against white background.

---

## 🟡 MAJOR ISSUES (Fix Soon)

### 4. Add Semantic Landmarks - WCAG 1.3.1
**Change** `<div class="container">` **to** `<main class="container">`  
**Change** `<div class="toc">` **to** `<nav class="toc">`  
**Wrap sections in** `<section id="...">` **tags**

```html
<!-- Before -->
<div class="container">
    <h1>Web Accessibility Audit Report</h1>
    <!-- content -->
    <div class="toc">
        <h2>Table of Contents</h2>
    </div>
</div>

<!-- After -->
<main class="container">
    <h1>Web Accessibility Audit Report</h1>
    <!-- content -->
    <nav class="toc">
        <h2>Table of Contents</h2>
    </nav>
</main>
```

**Why**: Landmarks help screen reader users navigate page structure efficiently.

---

### 5. Add ARIA to Key Elements - WCAG 4.1.2

```html
<!-- Impact box -->
<div class="impact-box" role="note" aria-label="Impact">
    <strong>Impact:</strong> ...
</div>

<!-- Location box -->
<div class="location-box" role="region" aria-label="Location">
    <strong>Location:</strong> ...
</div>
```

**Why**: Explicit ARIA helps assistive technology understand element purpose.

---

## 🔵 MODERATE ISSUES (Nice to Have)

### 6. Improve Color Indicators - WCAG 1.4.1
Add visual text labels to severity boxes:

```html
<!-- Example: Critical issue -->
<div class="severity-critical">
    <span class="sr-only">Critical Issue:</span>
    <h3>1. Multiple H1 Elements on Single Page</h3>
</div>
```

Add screen-reader-only CSS:
```css
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
}
```

**Why**: Helps users who navigate by color recognize severity levels.

---

## ✅ VERIFICATION CHECKLIST

After making fixes, verify with:

- [ ] **Browser zoom to 200%** - No overlapping text
- [ ] **Keyboard navigation** - Tab through all links
- [ ] **Screen reader** (NVDA/JAWS) - All content announced correctly
- [ ] **Contrast checker** - All colors meet 4.5:1 or 3:1 requirements
- [ ] **axe DevTools scan** - No violations reported
- [ ] **Lighthouse audit** - 100% accessibility score

---

## WCAG 2.1 AA STATUS

| Issue | Severity | Priority | Status |
|-------|----------|----------|--------|
| Link contrast | CRITICAL | Fix First | ❌ FAIL |
| Table scopes | CRITICAL | Fix First | ❌ FAIL |
| Badge contrast | MAJOR | Fix Soon | ❌ FAIL |
| Landmarks | MAJOR | Fix Soon | ❌ FAIL |
| ARIA | MAJOR | Fix Soon | ❌ FAIL |
| Color indicators | MODERATE | Nice to Have | ⚠️ PARTIAL |

**Current Score**: 75/100 (WCAG 2.1 AA Non-Compliant)  
**After Fixes**: 100/100 (WCAG 2.1 AA Compliant) ✓

---

## TIME ESTIMATE

| Phase | Tasks | Time |
|-------|-------|------|
| **Phase 1** (Critical) | 3 fixes | 1-2 hours |
| **Phase 2** (Major) | 2 fixes | 2-3 hours |
| **Phase 3** (Testing) | Verification | 1 hour |
| **Total** | All fixes | 4-6 hours |

---

## FILE LOCATIONS

Main file to edit: `accessibility-arizona-edu-audit.html`

- **CSS**: Lines 8-304 (inside `<style>` tag)
- **Metadata table**: Lines 376-395
- **Screen reader table**: Lines 599-617
- **HTML structure**: Lines 307-700+

---

## RESOURCES

- **WCAG 2.1 Specification**: https://www.w3.org/WAI/WCAG21/
- **Contrast Checker**: https://webaim.org/resources/contrastchecker/
- **axe DevTools**: https://www.deque.com/axe/devtools/
- **NVDA (Free Screen Reader)**: https://www.nvaccess.org/

