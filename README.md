# danielfreder.com

Dan Freder's portfolio. Plain HTML and CSS: no framework, no build step. Edit it visually with [pinedan](https://github.com/pal3vsky/pinedan), or by hand.

Every push to `main` is checked automatically (broken links, missing images, missing alt text). If the check passes, the site goes live on GitHub Pages about a minute later. If it fails, nothing changes on the live site and GitHub emails you what broke.

## What's where

```
site/                  everything in here is the website
  index.html           home page (installation), in the old Weebly style
  web.html, photo--video.html, other.html, bio--contact.html
                       the other home-page tabs
  images/<piece>/      photos for each piece, shared by both versions
  favicon.svg          the little "df" icon in the browser tab
  benslop/             the minimal redesign, at danielfreder.com/benslop
    index.html         list of works
    about.html         bio and contact
    work/*.html        one page per piece
  site.css             the building blocks every page is made of (from pinedan; don't edit)
  site.js              the photo viewer: click a photo, ←/→ through the set, Esc to close
  theme.css            your colours, fonts and spacing, one set per look ("classic" and "benslop")
scripts/check.ts       the link checker CI runs
.github/workflows/     the check-then-deploy pipeline
```

The old Weebly addresses (`/photo--video.html`, `/bio--contact.html`, …) are the real pages again, so old links people have shared still work. `/classic/` redirects to the home page.

## Editing

**With the editor (recommended):**

```sh
bun install       # first time, and after pinedan updates
bun run edit      # opens the editor in your browser
```

- Click any text and type. Cmd+B / Cmd+I / Cmd+U for bold, italic, underline. Click away to save.
- Click a photo or video to change it; drag photos from Finder onto the page to add them (they're resized for you); paste a YouTube, Vimeo, SoundCloud or Bandcamp link to embed it.
- "+" between blocks adds text, photos, galleries, videos or grids. Right-click anything for move, duplicate, align and delete.
- The tabs button manages the home-page tabs; "New page…" in Cmd+K makes a page that isn't a tab (like a new `benslop/work/` piece).
- The palette button changes colours and fonts.
- Cmd+Z undoes. Cmd+/ lists every shortcut. The bottom bar says what anything does when you hover it.
- When you're happy, press the cloud button to publish. It checks the site, saves your changes to GitHub, and the site updates about a minute later. If GitHub has newer changes it offers "Get latest" first.

The editor only changes the parts of the files you touched, so the history on GitHub stays readable.

**Small text fixes without the editor:** open the file on github.com, click the pencil icon, edit, then "Commit changes". That's it, it deploys itself.

**By hand:** pages are made of blocks: plain HTML elements marked with `data-block` (see [pinedan's block reference](https://github.com/pal3vsky/pinedan/blob/v0.1.0/docs/blocks.md)). The easiest way to add a piece by hand is to copy a similar page in `site/benslop/work/`, change its text and photos, and add a line for it to `site/benslop/index.html`. A YouTube ID is the part after `v=` in a YouTube link: `youtube.com/watch?v=`**`z1W_Oqdq9jc`**.

Links between pages must be relative (`work/pax.html`, `../../images/...`), never starting with `/`. The checker will tell you if one slips through.

## Previewing on your computer

Needs [Bun](https://bun.sh) (`curl -fsSL https://bun.sh/install | bash`).

```sh
bun run edit     # the editor, at http://localhost:8100/__pinedan/
bun run dev      # plain preview at http://localhost:8000
bun run check    # run the same link check CI runs
bun test         # test the checker itself
```

## Hosting and domain

Hosting is GitHub Pages (free). The pipeline is `.github/workflows/deploy.yml`: `check` runs on every push and pull request, and `deploy` runs only when `check` passes on `main`.

**One-time setup to point danielfreder.com at it:**

1. In the repo: Settings → Pages → Source: **GitHub Actions**.
2. Settings → Pages → Custom domain: `danielfreder.com`, save, then tick **Enforce HTTPS** once it becomes available.
3. At the domain registrar, replace the old Weebly DNS records with:

   | Type  | Name | Value                  |
   |-------|------|------------------------|
   | A     | @    | 185.199.108.153        |
   | A     | @    | 185.199.109.153        |
   | A     | @    | 185.199.110.153        |
   | A     | @    | 185.199.111.153        |
   | AAAA  | @    | 2606:50c0:8000::153    |
   | AAAA  | @    | 2606:50c0:8001::153    |
   | AAAA  | @    | 2606:50c0:8002::153    |
   | AAAA  | @    | 2606:50c0:8003::153    |
   | CNAME | www  | `danfreder.github.io` |

4. Optional but recommended: verify the domain under your GitHub account (Settings → Pages → Verified domains), so nobody else can claim it on GitHub.

DNS changes can take up to a day. Once the new site loads on danielfreder.com, the Weebly plan can be cancelled.

The `github.io` address keeps working behind the scenes and redirects to danielfreder.com.

**danfreder.com shows the same site.** GitHub Pages allows only one custom domain per repo, so danielfreder.com is the real address and danfreder.com forwards to it. At danfreder.com's registrar, turn on URL forwarding (sometimes called "redirect"):

- from `danfreder.com` and `www.danfreder.com`
- to `https://danielfreder.com`
- permanent (301), with the path kept, so `danfreder.com/benslop` lands on `danielfreder.com/benslop`

Don't point danfreder.com's DNS at GitHub as well. GitHub would refuse it because the domain isn't set on the repo.

## The two versions

The classic Weebly-style site is the home page. The minimal redesign lives at `/benslop/`. To delete the redesign, remove `site/benslop/`. Nothing in the classic pages links to it.
