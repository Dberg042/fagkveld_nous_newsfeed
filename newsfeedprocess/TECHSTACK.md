# Tech Stack & Architecture Decisions

This document describes the technologies, pipelines, and the reasoning behind the key decisions for the BKBD Newsfeed — a static news carousel that runs on office TVs and is updated daily by an autonomous agent.

---

## 1. High-Level Overview

BKBD Newsfeed is a **zero-backend, static** news display:

- **Frontend:** plain HTML/CSS/JS carousel, rendered fullscreen on TVs.
- **Hosting:** GitHub Pages, deployed via GitHub Actions.
- **Content pipeline:** an external agent ("Hermes") writes dated JSON files into the repo every morning.
- **Image pipeline:** a GitHub Actions job downloads, resizes, and commits optimized images back to the repo.
- **Release gate:** a manual `workflow_dispatch` flips a pointer file (`data/active.json`) to publish the day''s content.

The whole system is intentionally minimal — no database, no server, no CDN of our own.

---

## 2. Technologies

### Frontend
| Layer | Choice | Why |
|---|---|---|
| Markup | Static HTML (`index.html`, `test.html`) | No framework needed for a single rotating view. |
| Styling | Hand-written CSS + Tailwind via CDN | CDN avoids a build step; custom CSS handles TV-specific aspect-ratio rules. |
| Scripting | Vanilla JS (`js/app.js`, `js/carousel.js`) | Must run on Samsung Tizen 5.0 (Chromium ~63). No transpiler in the loop. |
| Fonts | Google Fonts (CDN) | Free, cached, no self-hosting. |

### Build / Automation
| Layer | Choice | Why |
|---|---|---|
| CI/CD | GitHub Actions | Tightly coupled with GitHub Pages, free for this scale. |
| Image processing | Node 20 + `sharp` + `node-fetch@2` | `sharp` (libvips) is the fastest mature image library; `node-fetch@2` keeps CommonJS simple. |
| Auto-commit | `stefanzweifel/git-auto-commit-action@v5` | Committing optimized images back to the repo turns the repo itself into our cache. |
| Caching | `actions/cache@v4` for `node_modules` and `optimized-images/` | Keeps Actions runs fast and avoids re-downloading unchanged images. |

### Content
| Layer | Choice | Why |
|---|---|---|
| Daily news | Hermes agent (external) writes `data/YYYY-MM-DD/news-*.json` | Hermes is owned by the platform team; we don''t modify it (token cost). |
| Active pointer | `data/active.json` (`{ "date": "YYYY-MM-DD" }`) | One file decides what the TV shows — trivial to reason about. |
| Birthdays | Optional `birthday.json` per date | Same schema treatment as news items. |

---

## 3. Pipelines

### 3.1 Daily Content Pipeline (Hermes -> Repo)
```
Hermes (06:00)
  commits data/2026-MM-DD/
    manifest.json
    news-*.json   (each may have image_url)
    birthday.json (optional)
```
Hermes does **not** touch `active.json` or any source file. It only drops new dated folders.

### 3.2 Image Optimization Pipeline (Push -> Pages)
Triggered on every push to `main` and on manual dispatch.

```
push to main
  -> .github/workflows/static.yml
       Setup Node 20
       Restore caches (node_modules, optimized-images/)
       npm ci
       node scripts/optimize-images.js
         scan data/**/news-*.json + birthday.json
         skip items without image_url
         skip cached items (local_image present + file on disk)
         download (15s timeout, custom UA)
         adaptive resize/compress until <=200KB
           Pass 1: 1920x1080 Q75 -> Pass 7: 1280x720 Q40
           fit: inside (aspect ratio preserved, never upscaled)
         write optimized-images/{id}_{YYMMDD}.jpg
         patch JSON with local_image: optimized-images/...
       git-auto-commit  chore: optimize new images [skip ci]
       upload-pages-artifact -> deploy-pages
```

Hard guarantees of the optimizer:
- **Exits 0 always.** A broken upstream image must never break a deploy.
- **<=200 KB output**, **<=1920x1080**, aspect ratio preserved.
- **Repo is the cache.** `optimized-images/` is committed, so re-runs are cheap.

### 3.3 Release Pipeline (Manual Pointer Update)
Triggered manually from the GitHub Actions UI (or the mobile app).

```
workflow_dispatch (optional target_date)
  -> .github/workflows/update-pointer.yml
       Resolve target date (input or newest data/YYYY-MM-DD/)
       Validate data/{date}/manifest.json exists
       Rewrite data/active.json (date, date_test, approved_at, approved_by)
       Commit chore: point active to {date}   <- NO [skip ci]
         -> triggers static.yml -> Pages deploy
```

The human-in-the-loop here is intentional: Hermes can be wrong, and a flipped pointer is the only thing that affects what the TV shows.

### 3.4 Runtime Display Loop (TV)
```
TV boots index.html (fullscreen)
  fetch data/active.json?t={timestamp}   (poll every 5 min)
  on date change -> reload page
  fetch data/{date}/manifest.json
  fetch each listed news-*.json
  render carousel (15s per slide, 600ms transition)
  image src chain: local_image -> image_url -> text fallback
```

---

## 4. Key Decisions & Trade-offs

### 4.1 Static hosting on GitHub Pages
**Decision:** Keep everything on GitHub Pages.
**Why:** Zero infra, zero cost, perfect uptime for our scale, native to where the content already lives.
**Trade-off:** Cannot do server-side image processing on request -> forced us into a build-time image pipeline. That turned out to be a feature, not a bug.

### 4.2 Repo as image cache
**Decision:** Commit `optimized-images/` back to the repo.
**Why:** GitHub Actions cache is opaque and can be evicted. The repo is durable, diffable, reviewable, and trivially restorable. Also makes local dev `git clone` produce a fully working site.
**Trade-off:** Repo size grows over time. Acceptable for our cadence (~10 images/day, <=200 KB each).

### 4.3 Adaptive multi-pass JPEG compression
**Decision:** Seven passes from 1920x1080 Q75 down to 1280x720 Q40, accept first <=200 KB.
**Why:** Tizen 5.0 TVs crash on large images (RAM exhaustion). 200 KB is the empirical safe ceiling. Multi-pass gives us best-quality-that-fits without manually tuning per image.
**Trade-off:** Some very busy images end up softer than ideal. Q40 is the floor — below that text becomes unreadable.

### 4.4 fit: inside, never cover/fill
**Decision:** Preserve aspect ratio at build time; let CSS handle display fitting.
**Why:** The site renders the same image both as a sharp foreground (object-fit: cover) and as a blurred background. If we crop at build time, the background blur loses context. CSS knows the viewport; the build script does not.
**Trade-off:** Output dimensions vary per image. The carousel layout has to (and does) handle that.

### 4.5 Tizen 5.0 syntax discipline
**Decision:** No optional chaining, no nullish coalescing, no String.prototype.matchAll, no top-level await in shipped JS.
**Why:** Tizen 5.0 ships Chromium ~63. A single unsupported token kills the entire bundle silently on the TV.
**Trade-off:** Slightly more verbose JS. We pay this cost knowingly.

### 4.6 Two HTML files (index.html + test.html)
**Decision:** Keep a structurally identical preview page that reads from `date_test` instead of `date`.
**Why:** Lets the operator preview tomorrow''s content from a phone before flipping the pointer.
**Trade-off:** Any structural HTML change must be mirrored. Enforced by `diff index.html test.html` discipline.

### 4.7 Three-way image src fallback
**Decision:** `local_image` -> `image_url` -> text fallback.
**Why:** Local is fastest and TV-safe. Remote is a backstop if a cache miss slipped through. Text fallback guarantees we never show a broken-image icon.
**Trade-off:** Remote fallback can still RAM-bomb a Tizen TV. Acceptable because it only triggers on a pipeline bug, not normal operation.

### 4.8 Manual pointer flip, not auto-publish
**Decision:** `update-pointer.yml` is `workflow_dispatch` only. No cron, no auto-trigger.
**Why:** Hermes occasionally produces a bad headline. The operator needs a hard gate. The mobile-app trigger makes this gate take ~10 seconds, not 10 minutes.
**Trade-off:** The TV won''t update if the operator forgets. Acceptable — yesterday''s content is fine.

### 4.9 [skip ci] discipline
**Decision:** Image-optimization auto-commits include `[skip ci]`; pointer-update commits do **not**.
**Why:** Image commits would otherwise cause an infinite Actions loop. Pointer commits must trigger a deploy.
**Trade-off:** None — just a rule to remember.

### 4.10 Hermes stays untouched
**Decision:** Never modify the Hermes agent for repo-side concerns.
**Why:** Token cost and ownership boundary. Hermes produces raw content; the repo handles everything else (optimization, fallback, gating).
**Trade-off:** We duplicate some logic (e.g., handling missing `image_url`) in our scripts instead of preventing it upstream.

---

## 5. Directory Layout

```
.
  .github/workflows/
    static.yml            # build + optimize + deploy
    update-pointer.yml    # manual release gate
  scripts/
    optimize-images.js    # Sharp-based adaptive optimizer
  data/
    active.json           # the only pointer that matters
    YYYY-MM-DD/           # one folder per day, written by Hermes
      manifest.json
      news-*.json         # may carry image_url + local_image
      birthday.json
  optimized-images/       # committed cache (NOT gitignored)
  css/style.css           # do not modify lightly
  js/
    app.js                # bootstrap + polling
    carousel.js           # slide rendering + image fallback
  index.html              # TV display
  test.html               # phone preview (kept in sync with index.html)
  package.json            # sharp, node-fetch
```

---

## 6. Operational Notes

- **GitHub Pages source:** must be set to **GitHub Actions**, not "Deploy from a branch". The `static.yml` workflow uses `actions/deploy-pages@v5` and is incompatible with branch-based publishing.
- **Permissions:** `static.yml` needs `contents: write` for auto-commit; `update-pointer.yml` needs `contents: write` for the pointer commit.
- **Browser support floor:** Samsung Tizen 5.0 (Chromium ~63). LG WebOS and Android TV in the fleet are newer.
- **TV cache busters:** `active.json` is fetched with `?t={timestamp}` to defeat GitHub''s CDN cache on the 5-minute poll.