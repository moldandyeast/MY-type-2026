# MY-Type

A typographic system in three voices. One CSS file. Three variable fonts. Twelve roles. One baseline grid.

Sans for clarity. Serif for reading. Mono for truth.

## Voices

| | Family | Designer | Source |
|---|---|---|---|
| Sans | [iA Writer Quattro](https://github.com/iaolo/iA-Fonts/tree/master/iA%20Writer%20Quattro) | iA | SIL OFL 1.1 |
| Serif | [Newsreader](https://github.com/productiontype/Newsreader) | Production Type | SIL OFL 1.1 |
| Mono | [Commit Mono](https://commitmono.com/) | Eigil Nikolajsen | SIL OFL 1.1 |

## Files

```
typography/
  typography.css       backbone — fonts, tokens, element defaults, utility classes
  patterns.css         optional — drop cap, indent mode, pull quote, code blocks, KPI, status
  index.html           showcase / specimen page
  iAWriterQuattro/     font files
  Newsreader/
  CommitMono/
```

## Use

Drop the CSS into your `<head>`:

```html
<link rel="stylesheet" href="typography.css">
<link rel="stylesheet" href="patterns.css">  <!-- optional -->
```

Then write semantic HTML, or apply the utility classes directly:

```html
<h1>A page title</h1>                       <!-- routed to t-title -->
<p  class="t-lede">An italic-serif lede.</p>
<p  class="t-prose">Long-form prose set in serif.</p>
<span class="t-tabular">$1,234.56</span>
<kbd  class="t-kbd">⌘ K</kbd>
```

## Scale

Twelve roles, base 17 px × ratio 1.250 (major third), every line-height a multiple of 4 px.

| Class | Family | Size / Line |
|---|---|---|
| `.t-display` | Sans | 52 / 56 |
| `.t-title` | Sans | 36 / 40 |
| `.t-heading` | Sans | 28 / 36 |
| `.t-subheading` | Sans | 21 / 28 |
| `.t-lede` | Serif italic | 21 / 32 |
| `.t-prose` | Serif | **17 / 28 (base)** |
| `.t-body` | Sans | 15 / 24 |
| `.t-caption` | Sans | 13 / 20 |
| `.t-micro` | Mono | 11 / 16 |
| `.t-code` | Mono | 13 / 20 |
| `.t-kbd` | Mono | 12 / 16 |
| `.t-tabular` | Mono | 13 / 20 |

## Override

Every value is a CSS custom property. Override at `:root` per project:

```css
:root {
  /* swap the neutral defaults for a brand palette */
  --paper:  #f8f4ec;
  --ink:    #1a1814;
  --muted:  #6c685e;

  /* tighten leading for a denser product UI */
  --t-prose-size: 18px;
  --t-body-line:  20px;

  /* or remap a role to a different family */
  --t-prose-family: var(--font-sans);
}
```

The five color tokens (`--paper`, `--ink`, `--muted`, `--rule`, `--tint`) are intentionally neutral and meant to be replaced.

## Patterns

`patterns.css` is opt-in. Each block is self-contained — copy what you need.

- **Reading**: drop cap, indent mode, pull quote, footnotes
- **Code**: paper / dark code blocks, ASCII rules, tonal syntax classes
- **UI**: KPI value, status badge, face-attribution tag
- **Mode overrides**: `body.ui-mono`, `body.ui-hybrid` to remap UI tokens per page

## License

- **Code** — MIT
- **Fonts** — SIL OFL 1.1 (see each font folder's license file)
