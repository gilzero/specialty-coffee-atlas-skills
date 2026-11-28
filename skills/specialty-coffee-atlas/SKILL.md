---
name: specialty-coffee-atlas
description: Curate, verify and maintain the café catalog of a city specialty-coffee atlas or guide app (e.g. a Hong Kong or Melbourne coffee atlas). Use this whenever work touches café listings — adding or removing a café, checking whether a shop is still open, fixing opening hours, map pins, addresses, websites or Instagram handles, matching or licensing café photos, choosing Editor's Picks, editing walks, district guides, quizzes or award/champion claims, auditing content before a release, deciding whether a brand counts as independent specialty or a chain, or starting a new city atlas — even if the user only says "is X still open?", "add this café", "fix the photos", "audit the shops" or "start a Melbourne version".
---

# Specialty coffee atlas curation

A good atlas makes one promise: **independent specialty coffee in this city, open today**, described accurately and shown with real photos. Every rule below protects one of those words. A smaller honest catalog beats a padded one — when a café can't meet the bar, it comes out.

## Start here

1. **Load the city profile.** Read `references/cities/<city>.md` if it exists (Hong Kong and Melbourne ship with this skill). For a new city, copy `references/city-profile-template.md` into the project and fill it in first — address data source, languages, chains to exclude, districts, local sources. Most mistakes in a new city come from skipping this.
2. **Read the project's own rules** if it has them (a content-strategy doc, an audit log, content tests). Project rules win over this skill where they're stricter.
3. Then follow the workflow below.

## The entry bar

A café is listed only when all of these hold. Where a project can, it should enforce them in tests so weaker content can't ship (see `references/verification-and-tests.md`).

| Bar | Rule |
| --- | --- |
| Specialty | Named roaster, traceable single origins or a seasonal filter, barista-led bar |
| Independent | Locally owned or founder-run; not majority-owned by a conglomerate; not on the city's chain list |
| Open now | Verified open at its listed address within the last ~180 days, with the date and sources recorded |
| Listed by the brand | A branch of a multi-branch brand appears in the brand's **own** current location list (website or Instagram bio/highlights) |
| Official channel | A verified Instagram account or website that is the café's own |
| Locatable | Address from the café's own channel; pin within ~50 m of the door, from an open address dataset |
| Accurate copy | Every language states the same facts; no opening hours in prose; no unverifiable superlatives |

Policy questions — a scale cap ("more than ~15 locations worldwide is a chain"), how many branches per brand, how to count roasteries, price tiers — belong to the project owner. Gather the data, flag cases, and don't change listings on your own judgement.

## Evidence: is it open today?

Strongest first:
1. The brand's own channel: website locations page, Instagram bio or highlights, a post within ~90 days.
2. A mall or venue directory.
3. A map platform's business status (e.g. Google `businessStatus` = OPERATIONAL).
4. Press or review sites dated within 12 months.

Press older than a year never verifies anything.

- **Remove** on two independent closure signals (e.g. a closed map listing plus absence from the brand's own list), or when a multi-branch brand's own current list omits the branch.
- **One signal → re-check.** Map platforms keep stale listings, and a closed old listing can sit beside an open new one — search by name before trusting "closed". Brand websites go stale too; when a website and the brand's Instagram disagree, the Instagram bio is usually more current.
- **Temporarily closed** → keep one release, remove if still closed at the next.
- A customer report or DM is a lead, not evidence.

## Map platform data: cross-check, never copy

Google Places (and most commercial map APIs) may not be stored beyond place IDs. Use them to *flag* problems, never as the source you write into the catalog:
- hours, addresses and websites come from the café's own channels, venue directories or dated press;
- pins come from an open, storable address dataset named in the city profile — move a pin only when that dataset and the map platform roughly agree;
- store only place IDs; serve photos live with attribution and cache them in memory only;
- keep audit output that contains platform values in an ignored scratch folder; written audit notes carry IDs and findings, not platform values.

## Photos

Priority: owner-licensed photos (written permission — a DM reply counts; credit the handle) → map-platform photos served live with "Photographer · Google Maps" credit → a neighbourhood illustration clearly labelled as an illustration. Never copy photos from Instagram, Threads, map platforms or review sites without permission, and never generate realistic images of a named shop — users will walk in expecting that room.

A photo must show *this* branch. When a match is a different or closed shop, record it in a reject list so the matcher never re-links it, and never hand-accept a match that is far from the pin. If the matcher can't find a café, the catalog address is usually wrong: fix it from the café's own channel first.

## Instagram

Use the owner's signed-in browser session **read-only**: read bios, highlights and post dates. Never follow, like, post or message — permission requests to shops are the owner's to send.

Every stored handle must be opened and confirmed as the café's own account (display name, bio, location). Plausible-looking handles are often dead or belong to strangers; one real catalog had 60 bad handles out of 195. A handle found by search or on a blog is only a candidate until opened. If no verified handle exists, store none rather than guess.

## Editorial

- Rankings, awards, competition results and festival dates carry a year in the copy and a source URL in the commit or change note. A claim about a named person that can't be found in published results is removed, not softened.
- Opening hours live only in the structured hours field — prose that repeats hours goes stale silently.
- When editing one language, diff it against the others; translated copy drifts (still vs sparkling water, 40 vs 80 seconds).
- Quiz questions need one defensible answer resting on verified facts. When a café closes, check every question whose *premise* mentions it, not just its link.

## Editor's Picks

A pick is a promise you'd send a friend there: at most one per brand, each with a real photo and a verified official channel, favouring single-location independents and roasting flagships over mall outlets. Keep picks to roughly 15% of the catalog or less.

## Workflow for any content change

1. Load the city profile and project rules.
2. Gather evidence. For big batches, parallel research agents work well — tell them the map platform is off-limits as a source and that anything unconfirmed must be reported as "unverified", never guessed.
3. Apply changes. For removals follow `references/closure-checklist.md`: a café is referenced from walks, district guides, badges, quizzes, chain-guard suggestions and other cafés' prose.
4. Update the verification record (date + sources) for every café you checked.
5. Update counts everywhere they appear (tests, README, store notes — plain text, no emoji in App Store Connect fields).
6. Run the project's QC and tests; write the round up in a dated audit note.

Read `references/lessons.md` before a large audit.

## Reporting back

Say what changed and on what evidence, what was removed and why, what couldn't be verified, and which decisions are the owner's. Mark anything unconfirmed as unverified — never present a guess as a finding.
