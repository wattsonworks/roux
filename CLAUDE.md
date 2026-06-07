# CLAUDE.md — ROUX (Safed luxury zimmer website)

## What this is
A vacation-rental (zimmer) marketing website for a large historic stone home in
**Safed (Tzfat / צפת)**, Israel. Goal: make visitors love the city + the house and
book via WhatsApp/phone. Built for **big families and groups**. See `PROMPT.md` for
the full build brief.

## The property (ground truth from owner)
- Historic Tzfat stone house, ~**450 sqm**, **HaPalmach St 68, Safed** (רחוב הפלמ"ח 68, צפת).
- **12 rooms**, **5 balconies**, **4 entrances**, a **back rooftop terrace** with a
  **clear view of Mount Meron & the tomb of Rabbi Shimon Bar Yochai (Rashbi)**.
- Built for large/multiple families; warm boho-chic interior, modern bathrooms,
  panoramic Galilee views.
- Pricing: **from 4,000 NIS / weekend** (present as "starting at").

## Contact (use everywhere)
- **Sarit** · **054-448-4285** · WhatsApp `https://wa.me/972544484285` ·
  `tel:+972544484285`. Sticky WhatsApp/call button on mobile.

## Selling points to push
Huge house that fits everyone + the most soulful city in Israel (Kabbalah, Four Holy
Cities) + steps from ancient synagogues, the Artists' Quarter and Jerusalem Street +
a rooftop looking straight at Rashbi/Meron (Lag BaOmer, sunsets) + a cool-summer
mountain escape. Great for extended-family Shabbatot, simchas, retreats, pilgrims.

## Area content to feature (real, famous; verify exact distances/hours)
Old City 16th-c. synagogues (Ari Ashkenazi/Sephardic, Abuhav, Yosef Caro, Alsheich);
old cemetery (Arizal, Yosef Caro, Alkabetz); Citadel/Metzuda lookout; Artists' Quarter;
Jerusalem St pedestrian mall; bakeries (Bella – confirm) & HaMeiri/Tzfat cheese;
Meron/Rashbi; Rosh Pina (~15m); Kinneret/Tiberias (~30–40m); Hula Valley; Mt Hermon
ski (~1–1.5h); Galilee wineries & Bar'am; Klezmer Festival; Lag BaOmer.

## Hard rules
- **Hebrew-first (RTL)** primary + **English** version, full parity (RU/FR optional later).
- **Mobile-first, truly responsive** — test 360–390px; header/nav must never overflow;
  CTAs thumb-reachable. Most traffic is mobile.
- **Do not invent**: reviews, exact distances, hours, capacity, or amenities. Use
  owner facts; mark uncertain area facts "approx." or confirm with Sarit. Accurate
  contact only.
- WhatsApp/call CTAs everywhere; SEO + `LodgingBusiness`/`VacationRental` JSON-LD
  (HaPalmach 68 Safed, +972544484285, from 4000 ILS); optimize the large photos.

## Assets
`img/` = 18 owner photos (exterior stone house, rooftop view collage, bedrooms,
bathrooms, balconies). Curate, rename meaningfully, optimize, pick the rooftop-view
hero. Request more from Sarit (each balcony, golden-hour view, kitchen, all bedrooms).

## Confirm with Sarit before publishing
Sleeping capacity & #bathrooms; kosher kitchen + Shabbat amenities + nearest shul on
foot + eruv; parking/AC/Wi-Fi/accessibility; min nights, weekend/holiday pricing,
deposit/cancellation; real reviews + listing links; exact Bella bakery + closest
synagogues.

## Repo / deploy
Local git repo on branch `main`. To link to GitHub: `gh auth login` then
`gh repo create roux --public --source=. --remote=origin --push` (or add a remote
manually). Then optionally enable GitHub Pages or deploy to Netlify.
