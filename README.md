# Beauty.css

**Beautiful typography for plain HTML.**

Beauty.css styles headings, paragraphs, links, tables, code and native forms with one stylesheet.
Style an entire page without adding classes, or use the prose stylesheet for one article and leave the rest of your site untouched.

**~5.4 KiB gzipped** · No JavaScript or dependencies · Light, dark and print styles

[![npm version](https://img.shields.io/npm/v/beauty-css)](https://www.npmjs.com/package/beauty-css)
[![MIT license](https://img.shields.io/npm/l/beauty-css)](https://github.com/zavarovkv/beauty-css/blob/main/LICENSE)
[![Build](https://github.com/zavarovkv/beauty-css/actions/workflows/ci.yml/badge.svg)](https://github.com/zavarovkv/beauty-css/actions/workflows/ci.yml)

**[See Beauty.css in action →](https://hugo-mini-demo.vercel.app/hello-world/)**

Explore typography, tables, blockquotes and code in Hugo Mini, a theme built with Beauty.css and custom fonts.

## Quick start

Choose **one** stylesheet for your page. In plain HTML, add its `<link>` to the document head.
If your bundler supports CSS package imports, install Beauty.css and use the corresponding `@import`.

```sh
npm install beauty-css
```

### Style the whole page

Start a blog, a personal site or a documentation page. Beauty.css centers the content,
sets a comfortable line length and styles semantic HTML without extra classes.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/beauty-css@0.6.1/dist/beauty.min.css" />
```

**npm**

```css
@import "beauty-css";
```

### Style just the article

Use the prose stylesheet for an existing site. Your navigation, page layout and forms
outside the article keep their styles.

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/beauty-css@0.6.1/dist/beauty.prose.min.css"
/>
```

**npm**

```css
@import "beauty-css/prose";
```

Wrap the content you want to style. This also works for HTML generated from Markdown.

```html
<article class="beauty">
  <h1>Field notes</h1>
  <p>The first ferry leaves before sunrise.</p>
</article>
```

For self-hosting, download [beauty.min.css](https://github.com/zavarovkv/beauty-css/releases/latest/download/beauty.min.css)
or [beauty.prose.min.css](https://github.com/zavarovkv/beauty-css/releases/latest/download/beauty.prose.min.css)
and use its local path in the link.

## Customize

Beauty.css uses system fonts and follows the reader’s color scheme. Override CSS variables
on `:root` for a whole page or on `.beauty` for an article.

```css
.beauty {
  --beauty-font: Georgia, serif;
  --beauty-font-size: 1.125rem;
}
```

## Documentation

- [CSS variables and colors](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#make-it-yours) · [Dark mode](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#color-schemes)
- [Reading and typography](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#reading-and-editorial-rhythm) · [Footnotes](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#lists-and-footnotes) · [Drop caps](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#drop-caps)
- [Tables](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#tables) · [Wide content](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#wide-content-and-accessibility) · [Optional file picker](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#file-picker)
- [Full reference](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md) · [Browser support](https://github.com/zavarovkv/beauty-css/blob/main/docs/reference.md#browser-support) · [Contributing](https://github.com/zavarovkv/beauty-css/blob/main/CONTRIBUTING.md)

Beauty.css grew out of [Hugo Mini](https://github.com/zavarovkv/hugo-mini) and works with any HTML site.
Created by [Konstantin Zavarov](https://zavarov.com/) · [MIT license](https://github.com/zavarovkv/beauty-css/blob/main/LICENSE)
