# msfonrouge.github.io

Personal site of Maximo Segundo Fonrouge. GitHub Pages publishes the `main` branch as is. There is no build step.

- The site lives at the root. Its live address is https://msfonrouge.com/ (custom domain since 2026-11-24, file `CNAME`; DNS in Cloudflare, records "DNS only"). msfonrouge.github.io redirects there.
- `new/index.html` only redirects to the home. The `/new/` link was shared before the move, so keep it.
- `scene/index.html` is the scene at the top of the home: a painted beach fogón in Canvas2D, shown in an `<iframe>`. Its source is `lab/style-painted/` (not published).
- `es/index.html` is the home in Spanish (since 2026-12-01). It must match the English home: a change to one goes to the other. Its links use `../`. Articles stay in English for now.
- `writing/<slug>/index.html` holds one article each, in prose with a date. The home has Projects, Writing and Elsewhere.
- `img/og.jpg` is the link preview image (1200×630), a still of the scene. Every page has `og:` tags that point to it. A new post needs the same tags.
- The Email link builds `hello@msfonrouge.com` on click, so bots do not read it from the page.
- `img/beach-night*.jpg` is the old Blender render (`scene/build.py`). The page does not use it now.

## Rules

- Write in English, except `es/index.html`. Keep the tone calm and personal, like felixrieseberg.com. No sales language.
- Each page is one HTML file with inline CSS. No frameworks.
- Check every change at 390 px and 1440 px wide. There must be no sideways scroll.
- The site is a personal site, not a work portfolio. No CV. Every number must come from real records. Do not name the client business or say the work was for one client.
- Health topics may appear, but only indirectly (no hospitals, patients or medical detail up front). Keep the story about the problem, not the medical setting.

## Rendering the old Blender scene

    blender -b -P scene/build.py -- --time night --out /tmp/night.png --width 1920 --height 1080 --samples 128
    sips -s format jpeg -s formatOptions 82 /tmp/night.png --out img/beach-night.jpg
    sips -Z 1100 -s format jpeg -s formatOptions 80 /tmp/night.png --out img/beach-night-small.jpg

A test render (`--width 800 --height 450 --samples 32`) takes about 15 s on the Mac. A full render takes about 3.5 min.
In a cloud session without a GPU it is much slower. There, change only the page, or install Blender first (`apt-get install blender`).
