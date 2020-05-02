# `<head>`

It includes `<meta>` and `<link>` tags that can be better understood by looking at the source code of [**index.html**](https://github.com/volodymyr-kushnir/volodymyrkushnir.com/blob/develop/index.html#L3-L46) and using an excellent [**HEAD**](https://github.com/joshbuchea/HEAD) for reference.

⚠️ Pay attention to the `<base>` tag, because external resources will be fetched relatively to the path defined in the `<base>` tag, even if the website is being served from the local development machine.

⚠️ [**base.css**](https://volodymyrkushnir.com/assets/stylesheets/base.css) can be included on any webpage with `<link rel="stylesheet" href="https://volodymyrkushnir.com/assets/stylesheets/base.css">` and it's okay for development, but it'd be better to copy the file and host it yourself before publishing the site to production, simply because backwards compatibility is not guaranteed and next versions may potentially break something.

# `<body>`

In this particular case `<body>` consists of `<dialog>`, `<header>`, `<main>`, `<footer>`, and `<script>`. **Only `<main>` tag is required** (it renders the actual résumé), whereas everything else is optional and may or may not be included on the page depending on the developer's choice, e.g. [**volodymyrkushnir.com**](https://volodymyrkushnir.com) uses `<dialog>` for slideshow, includes credits in the `<header>`, uses `<footer>` to explain the purpose of the website, and makes the résumé interactive by running JavaScript from the `<script>` tag.

``` html
  <!-- <dialog> -->
  <!-- <header> -->
  <!-- <main> -->
  <!-- <footer> -->
  <!-- <script> -->
```

## `<dialog>`

## `<header>`

## `<main>`

It all starts with the `main` container which wraps the `article` block that is positioned in the center of the screen so that left, right, and top margins are equal. It may have one or many `.page` blocks. Page will have a frame of a specific color if its `style` attribute includes `border-color` property. Pages will reduce their width and padding relative to the browser viewport width.

``` html
<main>
  <article>
    <div class="page" style="border-color: midnightblue;">
      <!-- Content -->
    </div>
  </article>
</main>
```