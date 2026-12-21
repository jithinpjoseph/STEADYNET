STEADYNET - HOST ON GITHUB PAGES AND INSTALL ON YOUR PHONE
==========================================================

FILES
  index.html               the app
  manifest.webmanifest     makes it installable
  sw.js                    offline caching
  icon-192.png, icon-512.png, icon-512-maskable.png

A) PUT IT ON GITHUB PAGES (from your phone or computer)
  1. Sign in at github.com and tap "+" > New repository.
  2. Name it steadynet, set it Public, tap Create repository.
  3. Tap "uploading an existing file" and upload ALL the files above
     (unzip first; do not upload the .zip itself).
     Files must sit in the repo root, not in a sub-folder.
  4. Tap Commit changes.
  5. Go to Settings > Pages. Under Build and deployment choose
     Source: Deploy from a branch, Branch: main, folder: / (root). Save.
  6. Wait 1-2 minutes. Your link will be:
       https://YOUR-USERNAME.github.io/steadynet/
     (GitHub shows it at the top of the Pages screen.)

B) INSTALL ON YOUR PHONE
  Android (Chrome):
     Open the link > menu (three dots) > Install app (or Add to Home screen).
  iPhone (Safari only):
     Open the link > Share button > Add to Home Screen > Add.

C) USING IT
  - It must be online for the ping and speed tests. The app shell itself
    opens offline.
  - The speed test runs about 8 s per direction with parallel streams.
    On fast links it can use up to about 40 MB down and 15 MB up;
    much less on slow links.
  - Speed tests use Cloudflare's public test servers. The first second
    (connection ramp-up) is excluded from the result.

D) UPDATING LATER
  Upload the new index.html over the old one on GitHub. If the phone shows
  the old version, change V='steadynet-v1' in sw.js to 'steadynet-v2'.
