# Improved Prompt for YogaHub Footer Social Icons Update

## Original Prompt
> Update the three icons in the yoga hub footer with the icons for Facebook, Instagram and YouTube. Replace the existing icons with the new ones.

## Issues with the Original Prompt

1. **Ambiguous icon source** - Does not specify where to obtain the new icons or what format to use
2. **Missing current state context** - Does not mention that Twitter needs to be replaced with YouTube
3. **No implementation guidance** - Does not specify the technical approach (SVG, icon font, emoji, etc.)
4. **Missing accessibility requirements** - Does not mention preserving aria-labels and other accessibility attributes
5. **No styling guidance** - Does not specify whether icons should match existing site styling

---

## Improved Prompt

### Task: Update Footer Social Media Icons

**Context:** The YogaHub landing page footer currently displays three social media icons: Instagram, Facebook, and Twitter. These icons are implemented using CSS pseudo-elements with emoji characters.

**Objective:** Replace the existing social media icons with proper SVG icons for Facebook, Instagram, and YouTube. The Twitter icon should be replaced with YouTube.

### Requirements

1. **Icon Format**
   - Use inline SVG icons for better scalability and customization
   - Source icons from a reliable icon library such as:
     - [Heroicons](https://heroicons.com/) - Outline style recommended
     - [Feather Icons](https://feathericons.com/) - Consistent stroke width
     - [Simple Icons](https://simpleicons.org/) - Brand-specific icons

2. **HTML Changes** (in [`index.html`](index.html:332-342))
   - Replace the `<span class="social-icon ...">` elements with inline SVG elements
   - Maintain the existing link wrapper structure: `<a href="#" class="social-link">`
   - Update the third icon from Twitter to YouTube
   - Preserve all accessibility attributes:
     - Keep `aria-label` on the anchor tags with appropriate text
     - Keep `aria-hidden="true"` on the SVG icons themselves

3. **CSS Changes** (in [`styles.css`](styles.css:1080-1082))
   - Update the `.social-icon` class to style SVG elements:
     - Set appropriate width and height (recommend 20px to match current size)
     - Set fill or stroke color to white or currentColor
     - Ensure proper centering within the `.social-link` container
   - Remove the old emoji-based pseudo-element approach

4. **Styling Consistency**
   - Icons should be visible on the dark footer background (currently `--color-text` / #2D3436)
   - Maintain the hover effect that changes the background to `--color-primary`
   - Ensure icons remain visible on hover (white fill/stroke)

5. **Accessibility**
   - Update aria-labels to reflect the correct platforms:
     - "Follow us on Facebook"
     - "Follow us on Instagram"  
     - "Follow us on YouTube" (replacing Twitter)
   - Add `aria-hidden="true"` to SVG elements since the label is on the parent link

### Expected HTML Structure After Changes

```html
<div class="social-links">
    <a href="#" class="social-link" aria-label="Follow us on Instagram">
        <svg class="social-icon" aria-hidden="true" ...>
            <!-- Instagram SVG path -->
        </svg>
    </a>
    <a href="#" class="social-link" aria-label="Follow us on Facebook">
        <svg class="social-icon" aria-hidden="true" ...>
            <!-- Facebook SVG path -->
        </svg>
    </a>
    <a href="#" class="social-link" aria-label="Follow us on YouTube">
        <svg class="social-icon" aria-hidden="true" ...>
            <!-- YouTube SVG path -->
        </svg>
    </a>
</div>
```

### Expected CSS Changes

```css
.social-icon {
    width: 20px;
    height: 20px;
    fill: currentColor;
    color: var(--color-white);
}
```

### Files to Modify
- [`index.html`](index.html) - Lines 332-342 (footer social links section)
- [`styles.css`](styles.css) - Lines 1080-1082 (social-icon class)

### Testing Checklist
- [ ] All three icons display correctly in the footer
- [ ] Icons are properly sized and aligned
- [ ] Hover effect works (background changes to primary color)
- [ ] Icons remain visible on hover
- [ ] Screen reader announces correct platform names
- [ ] Icons scale appropriately on mobile devices

---

## Summary of Improvements

| Aspect | Original | Improved |
|--------|----------|----------|
| Icon source | Not specified | Specific icon libraries recommended |
| Format | Not specified | Inline SVG for scalability |
| Current state | Not mentioned | Documents existing Twitter icon |
| Accessibility | Not mentioned | Detailed aria requirements |
| File locations | Not specified | Exact line numbers provided |
| Testing | Not mentioned | Comprehensive checklist included |
| Code examples | None | Before/after structure shown |
