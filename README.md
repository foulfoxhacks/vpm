# FoulFoxHacks Packages (VPM listing)

The VRChat Creator Companion listing for FoulFoxHacks world tools, home of **BetterYTS by FoulFoxHacks**.

**Add to VCC:** `https://vpm.foulfoxhacks.dev/index.json` · [one-click add](vcc://vpm/addRepo?url=https%3A%2F%2Fvpm.foulfoxhacks.dev%2Findex.json) · [listing page](https://vpm.foulfoxhacks.dev)

| Package | |
|---|---|
| `com.foulfoxhacks.core` | Shared UdonSharp building blocks |
| `com.foulfoxhacks.betteryts` | In-world ad-free YouTube search panel |
| `com.foulfoxhacks.betteryts.protv` | BetterYTS for ProTV 3 |
| `com.foulfoxhacks.betteryts.editor` | Unity editor tools |

Package source and docs: [foulfoxhacks/betteryts-vrchat](https://github.com/foulfoxhacks/betteryts-vrchat).

## How this repo works

Built from VRChat's [template-package-listing](https://github.com/vrchat-community/template-package-listing).

- [`source.json`](source.json) lists the GitHub repos whose releases are indexed (`githubRepos`).
- [`.github/workflows/build-listing.yml`](.github/workflows/build-listing.yml) runs VRChat's [package-list-action](https://github.com/vrchat-community/package-list-action):
  it reads every `.zip` in those releases, writes `index.json`, renders the landing page from [`Website/`](Website), and deploys to GitHub Pages.
  It runs on changes to `source.json` or `Website/`, every 6 hours, or manually (Actions > Build Repo Listing > Run workflow).
- `Website/CNAME` and the Pages custom-domain setting serve it at `vpm.foulfoxhacks.dev` (DNS: `CNAME vpm → foulfoxhacks.github.io`, not proxied).
- Pages source must be set to **GitHub Actions** (Settings > Pages).

The page follows the standard VCC listing layout (listing name, description, listing URL with Add to VCC and Copy, a short "how to add" help, and a searchable package table) in the [akasammythepuppy.me](https://akasammythepuppy.me) colours: warm near-black, cream and gold. It is plain HTML/CSS with no UI library; see `Website/styles.css`. `Website/index.html` is a Scriban template that package-list-action fills with every package at build time, so the package rows are in the served HTML. `Website/app.js` only adds the one-click VCC link, the copy button and search.


## Licensing status

The listing is based on `vrchat-community/template-package-listing`. The upstream template repository did not contain a root license file when reviewed on December 3, 2026, and this repository therefore does not add a blanket license for template-derived files. Package archives, package metadata, branding, and other third-party materials remain governed by their respective owners' terms. Obtain the relevant upstream permissions before reusing or redistributing template-derived material.
