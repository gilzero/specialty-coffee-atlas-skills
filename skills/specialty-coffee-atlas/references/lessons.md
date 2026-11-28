# Lessons from real audits

From building and auditing a 340-café Hong Kong atlas in 2026. Each cost time or nearly shipped wrong data.

- **Catalog handles are often invented.** 60 of 195 Instagram handles were dead or belonged to strangers (a private person, a foreign account, a clothing shop, an insurance agent). Open every one.
- **Search-sourced candidates lie too.** A suggested café handle was a gym. Confirm display name, bio and location before storing.
- **Name similarity is not identity.** A same-named roastery 18 km away was hand-accepted once; a "wrong" match later turned out to be the closed original. Check distance and branch, keep a reject list, and refuse distant hand-accepts.
- **Re-running a matcher can undo a manual unlink** — that's what the reject list prevents.
- **A missing map match usually means the catalog address is wrong.** Fix it from the café's own channel, then search again near the corrected pin.
- **Brand websites go stale.** Three brands' sites omitted branches their Instagram bios still listed. Check both before removing.
- **Unverifiable champion claims shipped.** Two "2026 winners" had no published results; they and everything built on them (quiz questions, a recipe attribution) had to go.
- **Prose duplicated hours** and drifted for 15 cafés in one release.
- **After-midnight closing** couldn't be represented until the hours model rolled closes into the next day.
- **Translations drifted** in nine places (water type, press time, place names).
- **One closure report is a lead.** Customers and old websites are both wrong sometimes.
- **App Store Connect rejects emoji** in What to Test / What's New.
- **Symlinked agent docs** (CLAUDE.md → AGENTS.md) mean one edit, not three.
- **Never commit API keys.** Check staged diffs for keys before every commit.
- **Copying map-platform data is tempting** for hours and pins; it's also against the platform's terms. Use it to flag, not to fill.
