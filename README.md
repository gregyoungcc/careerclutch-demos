# Career Clutch product demos

Public page with the five narrated Career Clutch demo videos (made for ACTE 2026).

- `index.html` – the page (logo, fonts and thumbnails are built in)
- `v/` – the five MP4s, each split into 3.5 MB parts (`d1.p0`, `d1.p1`…) that the page joins back together when a demo opens. Rebuild with `split -b 3500000 -d -a 1 video.mp4 v/dN.p`
- `share.jpg` – preview image when the link is shared

Links: `#2` opens demo 2; `#2/3` opens demo 2 at step 3. The "Copy link" button in the player copies the current demo and step.

All names, scores and data in the videos are illustrative.
