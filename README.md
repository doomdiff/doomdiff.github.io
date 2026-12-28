# doomdiff.github.io

Noor Abid's site. Plain HTML, no build step, no dependencies.

## Adding a post

1. Copy any file in `posts/` to a new name, e.g. `posts/git-doesnt-read-your-files.html`.
2. Change the `<title>`, the `<meta name="description">`, the `<h2>` and the date.
3. Write the body in `<p>` tags. Code blocks go in `<pre><code>...</code></pre>`.
4. Add it to the top of the list in `index.html`, copying the shape of an existing entry.
5. Commit and push. It's live in about a minute.

## Publishing

Repo must be named `doomdiff.github.io` under the `doomdiff` org, and Pages must be
switched on in Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.

The site is then at https://doomdiff.github.io
