# Zenobase Blog

## Posts

- Create a post with `pnpm hexo new "<title>"`. Install dependencies with `pnpm install --frozen-lockfile`.
- `alias` in the front matter keeps old Tumblr URLs working; don't remove it.
- Future-dated posts are published as soon as they're merged (`future: true`).

## Git and deployment

Every push to `main` deploys the site to GitHub Pages, so merging a pull request publishes it. `main` requires signed commits and rejects force pushes. Work on a branch and open a pull request against `main`.
