# omani-rial

A 1.5 KB font containing a single glyph: the new **Omani Rial sign** (`U+20C4`), introduced by the Central Bank of Oman in November 2025 and encoded in Unicode 18.0.

**Demo and usage guide:** https://milad-raeisi.github.io/omani-rial/

## Quick start (web)

```css
@font-face {
  font-family: "Omani Rial";
  src: url("https://milad-raeisi.github.io/omani-rial/omani-rial/omani-rial.ttf");
  unicode-range: U+20C4; /* only ever used for the rial sign */
  size-adjust: 76%;      /* matches the height of your digits */
  font-display: swap;
}

body {
  font-family: "Omani Rial", system-ui, sans-serif;
}
```

```html
<p>Total: &#x20C4; 12.500</p>
```

The guide also covers Flutter, Android, iOS and desktop apps.

## Files

- `omani-rial/omani-rial.ttf` — the font
- `index.html` — the one-page guide served by GitHub Pages

This is an independent community project and is not affiliated with the Central Bank of Oman.
