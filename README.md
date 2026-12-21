# Shadow Journal

A plain, private journal for meeting your shadow, built as closely as possible on C. G. Jung's own writings.

- Static site: `index.html`, `manifest.webmanifest`, icons. No build step, no server, no accounts, no analytics.
- Entries live only in the browser's localStorage on the device. Export/Import JSON in About.
- The page calls nothing outside itself (Content-Security-Policy `connect-src 'none'`), and uses system fonts.
- First launch on a site clears anything an older app stored on that same site (one time), so the journal starts fresh.

## Entry types
Reaction (complexes), Person (projection, dark or admired), Dream, Image or voice (active imagination), Just write. Each ends with one small step, which the app asks about the next day.

## Sources
Quotations are checked word for word against cited sources: Aion (CW 9ii §14, §15, §17, §423), CW 11 §131, CW 16 §470, CW 18 §507, Memories, Dreams, Reflections. Prompts are written in plain words, not copied from any guide. Inspired by Rafael Krüger's r/Jung guide.

## Deploy
Any static host. On Vercel: framework "Other", no build command, output directory = repo root. Pushes to main deploy.
