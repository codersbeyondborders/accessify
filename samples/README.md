# Accessibility Demo Sample Site

This is a static website intentionally created with accessibility issues for demonstration purposes.

## Intentional Accessibility Violations

This page contains the following accessibility issues that can be detected by Lighthouse:

1. **Missing `lang` attribute** - No language specified on `<html>` tag
2. **Generic page title** - Title is just "Page" instead of descriptive
3. **Missing alt text** - 5 images without alt attributes
4. **Poor color contrast** - Multiple instances of insufficient contrast ratios
5. **Form labels missing** - 3 form inputs without associated labels
6. **Heading hierarchy issues** - Skips from h3 to h4, missing h1 in hero, h1 used incorrectly
7. **Non-descriptive links** - "Click here" link text
8. **Missing semantic HTML** - No `<nav>`, `<main>`, `<footer>` elements
9. **Empty links** - Social media link with no text content
10. **No keyboard support** - Dropdown menu only works on hover
11. **No skip link** - Missing skip-to-content for keyboard navigation
12. **Button without accessible name** - CTA button relies on visual text only

## Deployment Instructions

### Option 1: GitHub Pages
1. Create a new repository
2. Push this file as `index.html`
3. Enable GitHub Pages in repository settings
4. Access at `https://yourusername.github.io/repo-name/`
5. Example: `https://codersbeyondborders.github.io/bad-website-sample-1/` or `https://codersbeyondborders.co.in/projects/bad-website/`

### Option 2: Netlify
1. Drag and drop this folder to Netlify
2. Get instant URL

### Option 3: Vercel
```bash
npm i -g vercel
vercel
```

### Option 4: Local Testing
```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Demo Workflow

1. Deploy this site to a public URL
2. Run Lighthouse accessibility audit (save as "before" report)
3. Add the URL to your accessibility remediation platform
4. Run the remediation process
5. Deploy the remediated HTML to a new URL
6. Run Lighthouse audit on remediated version (save as "after" report)
7. Compare the two reports to show improvements

## Expected Lighthouse Score

Before remediation: ~60-70/100 accessibility score
After remediation: Should improve to 90+/100
