# Slap of the Day

A silly satirical browser game by Flyingfunk. Grab the wad of cash and slap it round his face.

Play it, laugh, and if it made you smile, [buy us a coffee](https://ko-fi.com/flyingfunk).

## What's in here

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `img/`: background, character poses, cash and window cameo
- `snd/`: slap, swoosh and pain sound effects (original, made for this game)
- `fonts/`: Barlow and Barlow Condensed (SIL Open Font License, see `fonts/OFL.txt`)
- `js/three.min.js`: a trimmed build of three.js r128 (MIT licence) for the 3D wad

It's a plain static site: no build step, no server code, no database, no cookies.

## Run it locally

Browsers block some features when a page is opened straight from disk, so serve the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000

## Host it on GitHub Pages

1. In this repository, go to **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**.
3. After a minute or two the game is live at `https://<username>.github.io/<repository>/`.

### Use your own domain (IONOS)

1. In **Settings**, then **Pages**, then **Custom domain**, enter your domain and click **Save**.
2. In IONOS, open the domain's **DNS** settings and remove any default A or AAAA records for it.
3. For the main domain (`example.co.uk`), add four **A** records pointing to:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. For `www`, add a **CNAME** record pointing to `<username>.github.io`
5. DNS changes can take up to 24 hours. Once GitHub shows the domain as working, tick **Enforce HTTPS**.

## Legal

Satire and parody. See the **Privacy & legal** panel in the game for details and credits.

Flyingfunk © 2026. All rights reserved.
