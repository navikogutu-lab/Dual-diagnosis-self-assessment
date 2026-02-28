# Dual Diagnosis Self-Assessment Tool
### Discover Health Group

A confidential, embeddable dual diagnosis self-assessment tool for [discoverhealthgroup.com](https://discoverhealthgroup.com).

---

## Features

- **23 clinically-informed questions** across 3 sections (Mental Health, Substance Use, Life Impact)
- **Animated SVG donut gauges** on the results screen
- **Dual diagnosis risk assessment** with personalized messaging
- **Crisis flag** — if self-harm is indicated, 988 + 603-821-1333 surface prominently
- **CTA block** with same-day admission messaging and phone number
- **localStorage** — saves progress if the page is refreshed
- **Fully self-contained** — no external dependencies, no data stored server-side
- **Semantic HTML5 + modern CSS** (custom properties, `:has()`, `clamp()`, `@layer`, Grid, Flexbox)
- **Accessible** — ARIA roles/labels, `:focus-visible`, `prefers-reduced-motion`
- **Mobile-first responsive** + print-friendly

## Embed on Your Website

```html
<iframe
  src="PATH_TO/index.html"
  width="100%"
  style="border:none;border-radius:16px;min-height:820px;"
  title="Dual Diagnosis Self-Assessment"
  loading="lazy"
  id="dhg-assessment">
</iframe>

<script>
  window.addEventListener('message', e => {
    if (e.data.type === 'dhg-resize') {
      document.getElementById('dhg-assessment').style.minHeight = e.data.h + 'px';
    }
  });
</script>
```

## Brand

| Token | Value |
|-------|-------|
| Primary (Teal) | `#008EA6` |
| Dark (Navy) | `#213665` |
| Accent (Gold) | `#FFD302` |
| Font | System UI stack |

## Phone / CTA

**603-821-1333** — embedded throughout (welcome crisis link, results CTA, crisis alert)

## Files

| File | Description |
|------|-------------|
| `index.html` | Complete self-contained tool (HTML + CSS + JS) |
| `DHG-Logo.svg` | Discover Health Group logo (referenced by index.html) |

---

*Not a clinical diagnostic tool. For informational purposes only.*
