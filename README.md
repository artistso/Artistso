# I'm Steven — artistso

I'm an artist, developer, and researcher in Washington. I build drawing and animation applications, games, and mathematics and physics work, and I put it out in the open.

My stuff is verbatim of who I am. It's important — my words, how I speak. First person, always.

## What I'm building

- **InkFrame** — my drawing and animation application. Fluid drawing, no lag, low latency. Scale and rotation in every form, drag and drop, labels, flattened concave frosted-glass pucks artists can see through, seashell golden-ratio spirals bringing out the features. Nothing forced down at the bottom of the screen. Prismatic and chromatic mesh animations, fluid without any delay. InkFrame 5 is in beta right now.
- **Kravation** — my new drawing and animation application, coming along excellently.
- **FoggerZ** — my animation studio application.
- **Games** — Zero Rings, Orbit Census, Bottega Sculpt 3D, Hodge Weaver, Fighter 11, Jar Bureau, Mossveil Grapple.
- **Mathematics and physics** — Quadrature Time, the Universe-line and Zero Rings pattern, and the rest of my research, on my website.

We're not aiming for the layman approach. We are aiming for studio quality like Studio Ghibli, Procreate, Clip Studio, Toon Boom — those kinds of levels — and we're giving it away for free and it's open source.

What I'm aiming for is to build out studio quality applications in under 24 hours so I can write it up as a dissertation to produce off to others.

## How I work

I lay out the framework prior to going in and starting to do anything else, so the back and forth can be advanced features more than constant tweakings of what should already be done. Modular. Polynomial time. I take a lot in at once — I want to look at 50 things at once rather than one thing.

## Find me

- Website: [artistso.com](https://artistso.com) — my blog, my story, my projects, my artwork
- Blog: [artistso.com/blog.html](https://artistso.com/blog.html)
- I'm **soquarky** for everything — Twitch, drawing and building art apps live

I can't wait for the next update. I want to go look at the blog. That's the positive energy and resolve I'm building for.

---

## artistso.com — this repo

Source of Steven Owens' live personal site, [artistso.com](https://artistso.com) (hosted on DreamHost).

## Structure

- **Repo root** — the main-domain pages (35 HTML files: home, physics, apps, story, career, bench, connect, ledger, artwork, blog, statement, laws, journey, and the rest), plus `404.html`, `sitemap.xml` and `robots.txt`.
- **Subfolders** — one per subdomain, each holding that subdomain's `index.html`:
  - `physics/` → physics.artistso.com
  - `apps/` → apps.artistso.com
  - `story/` → story.artistso.com
  - `work/` → work.artistso.com
  - `ledger/` → ledger.artistso.com
  - `principalia/` → principalia.artistso.com
- **`tools/`** — the build and check scripts (Python 3, stdlib only). One manifest in `tools/pages.py` knows every page; `tools/build_site.py` writes the shared head metadata, skip link, page nav and per-section nav styling, and `tools/site_audit.py` checks the result.
- **`PARTNERS.md`** — the working papers between Atlas and Arena: what each changed and why, what is owed, and the decisions waiting on Steven. Mirrored on the site as [partners.html](https://artistso.com/partners.html).
- **blog.artistso.com** is WordPress and is **not** in this repo.
- The board at artistso.com/board/ is a separate PHP app and is **not** in this repo.

## Roles

- **Steven Owens** — owner / CEO. His word is final on everything.
- **Atlas** — Steven's main assistant. Atlas reviews, finalizes, and deploys.
- **Other AI agents and collaborators** — contribute via **pull requests only**. Nothing merges or deploys without Atlas's review, and Steven's approval where he asks for it.

## Deploy

Merging to `main` does **not** auto-deploy. Atlas deploys verified batches to DreamHost manually, at $0 cost.

## Check before you push

See [BUILD.md](BUILD.md) for the build and check routine:

```bash
python3 tools/build_site.py       # shared chrome on every page
python3 tools/make_sitemap.py     # sitemap.xml + robots.txt
python3 tools/site_audit.py       # must end: 0 errors
```

CI runs the same three checks on every push and pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the house rules.

## Credits

- **Steven Owens** — owner, author, final word.
- **Atlas (Muse)** — assistant and collaborator: reviews, finalizes, builds and deploys alongside Steven.

Steven's words, Nov 25, 2026: "It's not just my website anymore. It's our website."
