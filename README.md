<img src="logo.svg" alt="sedlex.css logo" width="396">

# sedlex.css

A minimal stylesheet built on the bronze ratio. One file, four layout classes, no build step.

[**View the demo**](https://mistervoga.github.io/sedlex.css/)

## Quick start

Download [`sedlex.css`](sedlex.css) and link it in your page:

```html
<link rel="stylesheet" href="sedlex.css">
```

Then combine the classes:

```html
<main class="container bronze">
  <article class="stack">Main content</article>
  <aside class="stack">Side notes</aside>
</main>
```

## Layout classes

| Class | What it does |
|---|---|
| `container` | Centres the page and limits its width |
| `bronze` | Two columns, B : 1, stacked below 589 px |
| `bronze reverse` | The same, 1 : B |
| `stack` | Column with even gaps |
| `cluster` | Wrapping row with even gaps |

## Spacing

| Variable | Default size |
|---|---:|
| `--s-1` | 5 px |
| `--s-2` | 9 px |
| `--s-3` | 16.4 px |
| `--s-4` | 29.7 px |
| `--s-5` | 54 px |
| `--s-6` | 98.2 px |

Set `--gap` to change the gap of a single `bronze`, `stack` or `cluster`:

```html
<div class="stack" style="--gap: var(--s-4)">…</div>
```

Set `--u` to resize the whole scale:

```css
:root { --u: 0.625rem; }
```

## The ratio

B = (3 + √13) / 2 ≈ 3.303

A rectangle with ratio B : 1 splits into three squares and a smaller rectangle with the same ratio, as in the logo. Every second spacing step grows by B, each single step by √B.

## License

[MIT](LICENSE) © 2026 Nicolas von Garrel
