# Abhay Chinivar

Blog about personal projects, Local AI, and whatever else my brain comes up with.

Built with [Jekyll](https://jekyllrb.com/) and published via [GitHub Pages](https://pages.github.com/) at <https://achinivar.github.io>.

## Writing a post

1. Create a Markdown file in `_posts/`, named `YYYY-MM-DD-title.md`:

   ```markdown
   ---
   layout: post
   title: "My post title"
   date: 2026-12-28 09:00:00 -0800
   ---

   First paragraph — this becomes the excerpt on the home page.

   Rest of the post in plain Markdown.
   ```

2. Commit and push to `main`. GitHub Pages rebuilds the site automatically
   (usually within a minute) and the post appears at the top of the home page.

Everything after the front matter is plain Markdown — headings, lists, links,
code blocks, and images all work as you'd expect.

No local install is needed to publish — GitHub builds the Jekyll site for you.
Edit `_config.yml` for the site title/description, `about.md` for the About
page, and `assets/css/style.css` for styling.

## Previewing locally (optional)

### Podman (Fedora Silverblue, no Ruby needed)

Run the same Jekyll version GitHub Pages uses, in a container — no package
installs needed on the immutable base image:

```sh
podman run --rm -it \
  -p 127.0.0.1:4000:4000 -p 127.0.0.1:35729:35729 \
  -v "$PWD":/srv/jekyll:Z \
  docker.io/jekyll/jekyll:pages \
  jekyll serve --host 0.0.0.0 --port 4000 --livereload
```

Then open <http://127.0.0.1:4000/> (use `127.0.0.1`, not `localhost`:
`localhost` resolves to IPv6 `::1` first on this machine, but Podman only
forwards IPv4). Port `35729` is for LiveReload, so pages refresh automatically
when you edit a file. Press `Ctrl+C` to stop. The image is downloaded
automatically the first time.

### Ruby and Bundler

```sh
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```
