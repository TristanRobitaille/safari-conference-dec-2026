# 2nd SAFARI Conference 2026

Website for the **2nd SAFARI Conference**, a two-day workshop where former SAFARI researchers and guests from academia and industry share their latest research.

- **Dates:** December 14–15, 2026
- **Venue:** ETH Zürich, Main Building (HG): room HG F 26.1 on Dec 14, room HG F 26.3 on Dec 15
- **Previous edition:** [1st SAFARI Conference 2025](https://events.safari.ethz.ch/SafariConference25/)

The site is a single Jekyll page ([index.md](index.md)), styled by [assets/css/style.scss](assets/css/style.scss) and the layout in [_layouts/default.html](_layouts/default.html). It reuses the layout of the Ramulator & DRAM Bender Tutorial @ MICRO 2026 site, restyled with SAFARI branding:
- the SAFARI logo ([assets/images/safari-logo.png](assets/images/safari-logo.png)) and favicon;
- SAFARI orange `#dc5f0b` and grey `#756d6a`, taken from the logo;
- Roboto, the font of safari.ethz.ch.

The colours are CSS variables at the top of [style.scss](assets/css/style.scss). Orange text uses slightly darker shades so it stays readable on white.

## Adding a speaker

1. Add an entry to [_data/speakers.yml](_data/speakers.yml) (the file header lists the fields). Speakers appear in the order of that file.
2. Add a square photo (about 360×360 JPEG) to [assets/images/speakers/](assets/images/speakers/) and put its file name in the entry's `photo` field. Without a photo, the card shows the speaker's initials.
3. Confirmed speakers who haven't sent details yet carry `coming_soon: true` and no title, abstract or bio; their card shows "Title to be announced". When their details arrive, add `title`, `abstract` and `bio` and delete the `coming_soon` line.
4. A keynote speaker gets `keynote: true`, which adds a "Keynote" badge.

Keynote speakers are listed first, then speakers with details, then the "coming soon" ones. The card markup is in [_includes/speaker-card.html](_includes/speaker-card.html). The talk title is always visible; the abstract and bio expand on hover (and are always shown on phones and tablets).

## Editing the agenda

The agenda is in [_data/schedule.yml](_data/schedule.yml); the file header explains the format. Each talk names a speaker exactly as in `speakers.yml`, and the agenda takes the affiliation and talk title from there. Until a speaker's details arrive, the agenda shows "Title to be announced". To move a talk, swap the `speaker` lines; the times stay where they are. In the agenda, each speaker's name links to their card.

## Previewing locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/safari-conference-dec-2026/ (the path comes from `baseurl` in [_config.yml](_config.yml)). GitHub's build uses Ruby 3.1. With Ruby 3.2 or newer, the pinned `github-pages` gem may fail to build locally (for example, `undefined method 'tainted?'`), so use Ruby 3.1 for local previews.

## Publishing

Every push to `main` runs [.github/workflows/jekyll.yml](.github/workflows/jekyll.yml), which builds the site and deploys it to GitHub Pages. One-time setup on GitHub:

1. **Settings → Pages → Build and deployment → Source:** choose **GitHub Actions**.
2. On a fork, open the **Actions** tab and enable workflows (forks start with them disabled).

The site is then served at `https://<owner>.github.io/<repo>/`. To serve it from a path on `events.safari.ethz.ch` (as the earlier SAFARI event sites are), whoever administers that server must point the new path at the GitHub Pages site. Then update `baseurl` and `url` in [_config.yml](_config.yml). If `baseurl` doesn't match the path the site is served from, the page loses its styling and images.

**Do not commit planning files.** Spreadsheets are git-ignored and excluded from the Jekyll build (see `exclude` in [_config.yml](_config.yml)), because they contain private speaker information.

---

**SAFARI Research Group** | ETH Zürich | [safari.ethz.ch](https://safari.ethz.ch/)
