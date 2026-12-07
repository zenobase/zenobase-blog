# Zenobase Blog

Hexo static site for [blog.zenobase.com](https://blog.zenobase.com), with the `beautiful-hexo` theme in `themes/`. See [README.md](README.md).

## Build and preview

- Node.js version in `.nvmrc`; pnpm version pinned in `package.json` (`packageManager`). Install with `pnpm install --frozen-lockfile`.
- `pnpm hexo generate` builds into `public/`; `pnpm hexo server` previews on http://localhost:4000/.

## Posts

- Posts live in `source/_posts/<year>/<year>-<month>-<day>-<title>.md`; create one with `pnpm hexo new "<title>"`.
- Images go in the folder of the same name next to the post (`post_asset_folder`) and are referenced by bare file name.
- `alias` in the front matter keeps old Tumblr URLs working; don't remove it.
- Future-dated posts are published too (`future: true`).

## Git and deployment

Every push to `main` builds and deploys the site to GitHub Pages, so merging a pull request publishes it. `main` requires signed commits and rejects force pushes. Work on a branch and open a pull request against `main`.
