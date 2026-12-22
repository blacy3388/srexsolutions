# SREX News — daily article routine

The news section lives at `https://srexsolutions.com/news/`. It is plain static
HTML — no CMS. One article = one HTML file + one card on the index + one
sitemap line.

## How a new article gets published

1. **Laz asks Yo** — e.g. "Yo, news post about smart plugs saving energy" (a
   topic, a product, or just "today's post"). Laz can also approve a topic Yo
   suggests (smart locks, smart devices, guesthouse/HMO running, product news).
2. **Yo drafts the article** from `news/_template.html`:
   - slug: short, lowercase, hyphens, with the main keyword
     (e.g. `smart-plugs-save-energy-guesthouse.html`)
   - unique `<title>` (keyword first) + 150–160 character meta description
   - one H1, keyword-rich H2s, 500–900 words, UK English
   - one relevant image in `assets/` with descriptive alt text
   - Article JSON-LD filled in, canonical set
   - a natural link to a product/service section of the homepage
3. **Laz approves before anything goes live.** Yo shows the draft (preview
   link or file). No article is published without Laz's OK.
4. **Yo publishes**: adds the article file, adds its card at the top of
   `news/index.html`, adds its URL to `sitemap.xml`, uploads to the server
   and pushes the same files to GitHub (`blacy3388/srexsolutions`).
5. Optional follow-ups Laz may ask for: share the link on the SREX/WWSA social
   accounts, or request indexing in Google Search Console.

## Topic ideas bank

- Choosing a smart lock for an HMO: what licensing officers actually check
- Smart plugs that pay for themselves in a guesthouse
- Door sensors + automations: lights that follow the guest, not a timer
- TTLock vs Yale: which smart lock for which door
- What is an RFID card pool, and why guests only get one after their first PIN
- Fire doors and smart locks: fitting locks without breaking compliance

## Rules

- Never invent prices, certifications or customer names.
- Prices on product cards come only from Laz.
- Keep the Login link to `/remotemanager/` intact in header and footer.
