# Testing Plan for YogaHub Landing Page

## Overview

This document outlines a comprehensive testing strategy for the YogaHub static landing page. Since this is a static HTML/CSS website with minimal JavaScript, the testing approach focuses on visual, accessibility, and cross-browser compatibility testing.

## Current Project Analysis

| Aspect | Status |
|--------|--------|
| Project Type | Static HTML/CSS website |
| JavaScript | Minimal (hamburger menu toggle only) |
| Dependencies | None (uses CDN for fonts) |
| Build Process | None required |
| Current Testing | Manual browser testing only |

---

## Testing Strategy Overview

```mermaid
flowchart TB
    subgraph Automated Testing
        A[HTML Validation] --> B[CSS Linting]
        B --> C[Accessibility Testing]
        C --> D[Performance Testing]
    end
    
    subgraph Manual Testing
        E[Cross-Browser Testing] --> F[Responsive Testing]
        F --> G[Visual Regression Testing]
    end
    
    subgraph CI/CD Integration
        H[Pre-commit Hooks] --> I[GitHub Actions]
        I --> J[Automated Reports]
    end
    
    Automated Testing --> Manual Testing
    Manual Testing --> CI/CD Integration
```

---

## Phase 1: Automated Testing

### 1.1 HTML Validation

**Tool:** W3C Markup Validator or html-validate

**What to Test:**
- Valid HTML5 syntax
- Proper nesting of elements
- Required attributes present (alt, aria-label, etc.)
- No deprecated elements

**Implementation:**
```bash
# Install html-validate
npm install --save-dev html-validate

# Create config file .htmlvalidate.json
{
  "extends": ["html-validate:recommended"],
  "rules": {
    "no-inline-style": "warn"
  }
}

# Run validation
npx html-validate index.html
```

**Test Cases:**
| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| HTML-001 | Validate index.html | No errors, warnings acceptable |
| HTML-002 | Check all images have alt attributes | All images have alt text |
| HTML-003 | Verify aria-labels on interactive elements | All buttons/links have accessible names |

---

### 1.2 CSS Linting

**Tool:** Stylelint

**What to Test:**
- Consistent formatting
- No duplicate properties
- Valid CSS syntax
- Proper use of CSS variables
- No deprecated properties

**Implementation:**
```bash
# Install stylelint
npm install --save-dev stylelint stylelint-config-standard

# Create config file .stylelintrc.json
{
  "extends": ["stylelint-config-standard"],
  "rules": {
    "color-hex-length": "long",
    "selector-class-pattern": null
  }
}

# Run linting
npx stylelint styles.css
```

**Test Cases:**
| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| CSS-001 | Validate styles.css | No errors |
| CSS-002 | Check CSS variable usage | Variables used consistently |
| CSS-003 | Verify no duplicate properties | No duplicates found |

---

### 1.3 Accessibility Testing

**Tool:** axe-core or pa11y

**What to Test:**
- WCAG 2.1 AA compliance
- Color contrast ratios
- Keyboard navigation
- Screen reader compatibility

**Implementation:**
```bash
# Install pa11y
npm install --save-dev pa11y

# Run accessibility test
npx pa11y https://ckashby.github.io/digitalclay/
```

**Test Cases:**
| Test ID | Description | Expected Result |
|---------|-------------|-----------------|
| A11Y-001 | Color contrast check | All text meets 4.5:1 ratio |
| A11Y-002 | Keyboard navigation | All interactive elements focusable |
| A11Y-003 | Screen reader test | Content announced correctly |
| A11Y-004 | Skip navigation | Skip link present and functional |
| A11Y-005 | Form labels | All form inputs have labels |

---

### 1.4 Performance Testing

**Tool:** Lighthouse CLI

**What to Test:**
- Page load time
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- Total page size

**Implementation:**
```bash
# Install Lighthouse
npm install --save-dev lighthouse

# Run performance test
npx lighthouse https://ckashby.github.io/digitalclay/ --output html --output-path ./reports/lighthouse.html
```

**Target Metrics:**
| Metric | Target | Current |
|--------|--------|---------|
| Performance Score | > 90 | TBD |
| FCP | < 1.8s | TBD |
| LCP | < 2.5s | TBD |
| CLS | < 0.1 | TBD |
| Total Size | < 500KB | TBD |

---

## Phase 2: Manual Testing

### 2.1 Cross-Browser Testing

**Browsers to Test:**
| Browser | Version | Priority |
|---------|---------|----------|
| Chrome | Latest | High |
| Safari | Latest | High |
| Firefox | Latest | High |
| Edge | Latest | Medium |
| Safari iOS | Latest | High |
| Chrome Android | Latest | Medium |

**Test Cases:**
| Test ID | Description | Chrome | Safari | Firefox | Edge |
|---------|-------------|--------|--------|---------|------|
| XB-001 | Page renders correctly | ☐ | ☐ | ☐ | ☐ |
| XB-002 | Navigation works | ☐ | ☐ | ☐ | ☐ |
| XB-003 | Hamburger menu functions | ☐ | ☐ | ☐ | ☐ |
| XB-004 | SVG icons display | ☐ | ☐ | ☐ | ☐ |
| XB-005 | Fonts load correctly | ☐ | ☐ | ☐ | ☐ |
| XB-006 | Hover effects work | ☐ | ☐ | ☐ | ☐ |
| XB-007 | Smooth scrolling works | ☐ | ☐ | ☐ | ☐ |

---

### 2.2 Responsive Testing

**Breakpoints to Test:**
| Breakpoint | Width | Device Type |
|------------|-------|-------------|
| Small Mobile | 320px | iPhone SE |
| Mobile | 375px | iPhone 12/13 |
| Large Mobile | 480px | Large phones |
| Tablet | 768px | iPad |
| Desktop | 1024px | Small laptops |
| Large Desktop | 1200px+ | Monitors |

**Test Cases:**
| Test ID | Breakpoint | Description | Expected Result |
|---------|------------|-------------|-----------------|
| RWD-001 | 320px | Content readable | No horizontal scroll |
| RWD-002 | 480px | Hamburger menu visible | Menu toggle works |
| RWD-003 | 768px | Two-column layouts | Grid adjusts correctly |
| RWD-004 | 1024px | Full navigation visible | Desktop layout |
| RWD-005 | All | Images scale properly | No overflow |
| RWD-006 | All | Text readable | No overlapping |

---

### 2.3 Visual Regression Testing

**Tool:** Percy or BackstopJS

**What to Test:**
- Consistent appearance across deployments
- No unintended visual changes
- Component-level snapshots

**Implementation with BackstopJS:**
```bash
# Install BackstopJS
npm install --save-dev backstopjs

# Initialize config
npx backstop init

# Create scenarios in backstop.json
{
  "scenarios": [
    {
      "label": "Homepage",
      "url": "https://ckashby.github.io/digitalclay/",
      "selectors": ["document"],
      "misMatchThreshold": 0.1
    },
    {
      "label": "Footer",
      "url": "https://ckashby.github.io/digitalclay/",
      "selectors": [".footer"]
    }
  ]
}

# Run visual tests
npx backstop test
```

**Snapshots to Capture:**
| Snapshot ID | Component | Viewports |
|-------------|-----------|-----------|
| VIS-001 | Full page | Desktop, Tablet, Mobile |
| VIS-002 | Navigation | Desktop, Mobile |
| VIS-003 | Hero section | All viewports |
| VIS-004 | Feature cards | Desktop, Mobile |
| VIS-005 | Pricing cards | Desktop, Mobile |
| VIS-006 | Footer | All viewports |

---

## Phase 3: CI/CD Integration

### 3.1 GitHub Actions Workflow

Create `.github/workflows/test.yml`:

```yaml
name: Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm ci
        
      - name: HTML Validation
        run: npx html-validate index.html
        
      - name: CSS Linting
        run: npx stylelint styles.css
        
      - name: Accessibility Test
        run: npx pa11y https://ckashby.github.io/digitalclay/
        continue-on-error: true
        
      - name: Lighthouse Audit
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: https://ckashby.github.io/digitalclay/
          uploadArtifacts: true
```

---

### 3.2 Pre-commit Hooks

Using Husky for git hooks:

```bash
# Install husky
npm install --save-dev husky lint-staged

# Setup husky
npx husky init

# Add pre-commit hook
echo "npx lint-staged" > .husky/pre-commit
```

**package.json:**
```json
{
  "lint-staged": {
    "*.html": ["html-validate"],
    "*.css": ["stylelint"]
  }
}
```

---

## Test Execution Schedule

| Test Type | Frequency | Trigger |
|-----------|-----------|---------|
| HTML Validation | Every commit | Pre-commit hook |
| CSS Linting | Every commit | Pre-commit hook |
| Accessibility | Every PR | GitHub Actions |
| Performance | Every PR | GitHub Actions |
| Visual Regression | Before release | Manual trigger |
| Cross-Browser | Before release | Manual testing |
| Responsive | Before release | Manual testing |

---

## Bug Reporting Template

```markdown
## Bug Description
[Clear description of the bug]

## Environment
- Browser: [e.g., Chrome 120]
- Device: [e.g., iPhone 13]
- OS: [e.g., iOS 17]
- Viewport: [e.g., 375px]

## Steps to Reproduce
1. Navigate to...
2. Click on...
3. Observe...

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happened]

## Screenshots
[If applicable]

## Severity
- [ ] Critical: Site unusable
- [ ] High: Major feature broken
- [ ] Medium: Feature partially broken
- [ ] Low: Minor issue
```

---

## Test Report Template

```markdown
# Test Report - [Date]

## Summary
- Total Tests: X
- Passed: X
- Failed: X
- Skipped: X

## Automated Tests
| Category | Status | Details |
|----------|--------|---------|
| HTML Validation | ✅ Pass | No errors |
| CSS Linting | ✅ Pass | No errors |
| Accessibility | ⚠️ Warning | 2 contrast issues |
| Performance | ✅ Pass | Score: 95 |

## Manual Tests
| Category | Status | Notes |
|----------|--------|-------|
| Cross-Browser | ✅ Pass | Tested on Chrome, Safari, Firefox |
| Responsive | ✅ Pass | All breakpoints verified |
| Visual | ✅ Pass | No regressions detected |

## Issues Found
1. [Issue description and severity]

## Recommendations
1. [Recommendation for improvement]
```

---

## Implementation Checklist

### Phase 1: Setup
- [ ] Initialize npm project (package.json)
- [ ] Install testing dependencies
- [ ] Configure HTML validator
- [ ] Configure CSS linter
- [ ] Configure accessibility tester

### Phase 2: CI/CD
- [ ] Create GitHub Actions workflow
- [ ] Setup pre-commit hooks
- [ ] Configure test reports

### Phase 3: Documentation
- [ ] Document test procedures
- [ ] Create bug report template
- [ ] Create test report template

### Phase 4: Execution
- [ ] Run initial test suite
- [ ] Document baseline metrics
- [ ] Fix any critical issues
- [ ] Schedule regular testing

---

## Estimated Effort

| Phase | Tasks |
|-------|-------|
| Phase 1: Setup | Configure npm, install tools, create configs |
| Phase 2: CI/CD | Create workflows, setup hooks |
| Phase 3: Documentation | Write procedures, templates |
| Phase 4: Execution | Run tests, fix issues, document results |

---

## Notes

- Testing should not slow down development velocity
- Focus on high-impact tests first (accessibility, cross-browser)
- Visual regression testing is optional for small projects
- Performance testing helps identify optimization opportunities
- Consider adding E2E tests if JavaScript functionality expands
