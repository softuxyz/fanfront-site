# FanFront website

The intro site for [FanFront](https://github.com/softuxyz/fanfront), a self-hosted, ad-free front end for Fandom wikis.

It's plain HTML and CSS with no build step: `index.html`, `style.css` and `assets/`.

## Preview locally

```bash
python3 -m http.server 8090
```

Then open <http://localhost:8090>.

## Deploy

Any static host works. Point it at the repository root and leave the build command empty.

- **Cloudflare Pages:** create a project from this repo, framework preset *None*, build output directory `/`.
- **GitHub Pages:** Settings → Pages → *Deploy from a branch* → `main` / root.

## License

[MIT](LICENSE). Screenshots show wiki content from the Minecraft Wiki on Fandom (CC BY-SA). FanFront isn't affiliated with Fandom.
