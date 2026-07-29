# Phaida Ventures website

Plain static HTML. No build step, no framework, no JavaScript anywhere on the site.
Every page is a finished `.html` file you can open, read, and edit directly.

## Preview it locally

```
cd phaida-website
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Use a server rather than double clicking the files: all links and assets are
root relative (`/assets/...`), so `file://` will not resolve them.

## Deploy it

Upload the whole folder to any static host: Netlify, Cloudflare Pages, Vercel,
GitHub Pages, or ordinary shared hosting. There is nothing to build or install.

Two host settings worth setting:

- Serve `404.html` for missing pages.
- Point the apex domain and `www` at the same place, and keep `www` canonical,
  since that is what the `<link rel="canonical">` tags say.

## Folder map

```
index.html                     Home
about/                         About the firm
didem-gordon/                  Didem Gordon profile
practice/                      Practice overview
practice/governance/           Governance and board advisory
practice/responsible-ai/       Responsible AI
practice/strategic-advisory/   Impact and strategic advisory
track-record/                  Track record
speaking/                      Speaking and teaching
collaborate/                   Collaborate
contact/                       Contact
insights/                      Insights index
insights/<slug>/               One folder per essay
404.html                       Not found page
robots.txt, sitemap.xml        Search engine plumbing

assets/css/site.css            The entire design system, one file
assets/fonts/                  Self hosted Newsreader and Inter, woff2
assets/img/                    Logos, favicons, portrait, social cards

_templates/page.html           Starting point for a new page
_templates/insight.html        Starting point for a new essay
_templates/components.html     Visual reference of every layout component
```

A URL like `phaidaventures.com/insights/comply-or-explain-for-ai` is simply the
folder `insights/comply-or-explain-for-ai/` containing an `index.html`.

## House style

**No em dashes anywhere on the site.** Use a comma, a colon, a full stop, or a
rewrite. En dashes in number ranges such as 2007 to 2014 are written out as
"to". Check before publishing:

```
grep -rn "—" --include="*.html" .
```

That command should return nothing.

Other conventions in use:

- British English spelling.
- Curly quotes and apostrophes, written as `&rsquo;` `&ldquo;` `&rdquo;`.
- Turkish characters are written as HTML entities, for example `T&uuml;rkiye`,
  `Ecza&ccedil;&#305;ba&#351;&#305;`. This keeps the files safe to move between
  editors regardless of encoding.
- Interpuncts as separators, written `&middot;`.
- The telephone number is deliberately not published anywhere on the site.
  Contact routes are email and LinkedIn only.

## How to add a new essay

1. Create a folder under `insights/` named after the URL you want, for example
   `insights/board-oversight-of-ai/`.
2. Copy `_templates/insight.html` into it as `index.html`.
3. In the `<head>`, replace:
   - `<title>` and `og:title` and `twitter:title` with the real title
   - the `description`, `og:description` and `twitter:description` with the standfirst
   - every occurrence of `/insights/SLUG/` with the real URL
   - `article:published_time`, `datePublished` and `dateModified` with the date
   - the two `article:tag` values and the `keywords` field with the real topics
4. In the body, replace the title, standfirst, topics, date, reading time, and
   write the article. One `<p>` per paragraph. Use `<h2>` for sections.
5. Add a matching `<article class="insight-row">` block at the top of
   `insights/index.html`. Copy an existing one.
6. Add the new URL to `sitemap.xml`.
7. Optionally add the essay to the two cards on the home page.

### Footnotes

Footnotes are plain anchor links, no library involved. In the text:

```html
...the technical standards were unfinished.<sup class="footnote-ref"><a href="#fn1" id="fnref1">1</a></sup>
```

And at the end of the `<div class="prose">` block:

```html
<hr class="footnotes-sep">
<section class="footnotes">
  <h2 class="footnotes-title">Notes</h2>
  <ol class="footnotes-list">
    <li id="fn1">The note text. <a href="#fnref1" class="footnote-backref" aria-label="Back to text">&#8617;</a></li>
  </ol>
</section>
```

Number them `fn1`, `fn2`, `fn3` and match each `fnref` to its `fn`.

### Social preview images

Every page declares an `og:image` of 1200 by 630 pixels. Pages without their own
card fall back to `/assets/img/og-default.png`, which is fine. To give an essay
its own card, add a 1200 by 630 PNG to `assets/img/` and point `og:image` and
`twitter:image` and the schema `image` at it.

After publishing, paste the URL into
<https://www.linkedin.com/post-inspector/> once. LinkedIn caches previews
aggressively and the inspector is how you force a refresh.

## How to add a new page

1. Create a folder, for example `governance-index/`.
2. Copy `_templates/page.html` into it as `index.html`.
3. Replace the title, description and canonical URL in the `<head>`.
4. Write the body using the components in `_templates/components.html`.
5. Add the URL to `sitemap.xml`, and to the navigation and footer if it belongs there.

## Changing the navigation or footer

The header and footer are repeated inside every HTML file. That is the cost of
having no build step. To change them, edit one file to get the markup right,
then apply the same change to every other `.html` file. The markup to look for
is between `<header class="site-header">` and `</header>`, and between
`<footer class="site-footer">` and `</footer>`.

To find every file that needs the change:

```
grep -rl "site-header" --include="*.html" .
```

## The visual layer

There are no stock photographs on this site. The imagery is original artwork
generated for the brand, so nothing is licensed from a third party and nothing
loads from an external server.

| File | What it is | Where it appears |
| --- | --- | --- |
| `art-horizon.svg` | A lens of horizontal lines that breathes | Dark navy bands |
| `glyph-governance.svg` `glyph-ai.svg` `glyph-impact.svg` | One line drawing per practice area | Practice rows and pages |
| `didem-duotone.jpg` | The portrait mapped to brand navy | Dark band on the home page |
| `og-*.png` | The 1200 by 630 social cards | Link previews, and as thumbnails on insight cards |

Each SVG carries its own animation inside the file, along with its own
`prefers-reduced-motion` opt out, which is why they can be dropped in with a
plain `<img>` tag and still move. To change how an artwork looks, open the SVG
and edit the colours or the `@keyframes` block at the top.

Decorative images must always carry `class="art"`, `alt=""` and
`aria-hidden="true"` so screen readers skip them.

### Motion

Three mechanisms, all CSS:

- `class="enter"` plus `enter-1` to `enter-4` fades a block up once on page
  load. Use it only above the fold.
- `class="reveal"` fades a block up as it scrolls into view, using
  `animation-timeline: view()`. Browsers that do not support it simply show the
  content, and it is wrapped in `@supports` so there is no risk of a blank page.
- The artwork animates itself from inside its own SVG.

Anyone who has "reduce motion" switched on in their operating system gets a
completely still site.

### Colour

The blue is sampled from the original logo artwork, `#517DA4`. Around it sit a
deep navy for dark sections, a pale sky for accents on dark, and one warm brass
tone used sparingly so the palette is not entirely cool. All of them are tokens
in `:root`.

## Changing the look

Everything is in `assets/css/site.css`. The top of the file has a `:root` block
of design tokens. Changing a value there changes the whole site:

| Token | What it controls |
| --- | --- |
| `--ink` | The near black used for body text and solid buttons |
| `--blue` | The brand blue taken from the logo |
| `--navy` `--navy-deep` `--navy-ink` | The dark bands and the footer |
| `--sky` `--mist` | Pale blues for accents on dark backgrounds |
| `--brass` | The one warm accent, used sparingly |
| `--paper` | The warm off white page background |
| `--paper-2` | The alternating band background |
| `--line` | Hairline rules |
| `--serif` | Display and reading typeface, currently Newsreader |
| `--sans` | Interface and label typeface, currently Inter |
| `--container` | Maximum page width |
| `--prose` | Maximum width of essay text |

The fonts are self hosted in `assets/fonts/`, so the site loads no third party
resources and sets no cookies.

## The mobile menu

The menu opens with a hidden checkbox and a label, styled entirely in CSS. It
needs no JavaScript. If you add or remove navigation links, edit the `<nav>`
block; nothing else has to change.

## Logo files

`assets/img/` holds the logo redrawn as vector artwork from the original
supplied file:

- `logo-lockup.svg` and `logo-lockup-inverse.svg`, horizontal, used in the
  header and footer
- `logo-stacked.svg` and `logo-stacked-inverse.svg`, mark above wordmark
- `logo-mark.svg`, `logo-mark-inverse.svg`, `logo-mark-blue.svg`, the monogram alone
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `favicon-512.png`
