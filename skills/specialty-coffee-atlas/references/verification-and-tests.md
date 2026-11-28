# Making the bar enforceable

Rules written only in a document drift. Put the important ones into data and tests so a weaker listing fails the build.

## Verification record per café

Store, for every café: the date it was last verified open at its address, and the sources used.

```swift
enum VerificationSource: String { case mapListing, instagram, officialSite, venueDirectory, press, reviewSite }
struct CafeVerification { let verifiedOn: String /* yyyy-MM-dd, city time zone */; let sources: [VerificationSource] }
```

Keep the records keyed by café ID, outside the main catalog entries if the catalog is large.

## Tests worth having

| Test | Fails when |
| --- | --- |
| Verification freshness | any record is older than the window (e.g. 180 days), or a café has no record, or a record has no sources |
| Records match catalog | a record exists for a removed café or a café lacks one |
| Official channel | a café has neither a verified Instagram account nor a website and is not on an explicit known-gaps list |
| Known gaps only shrink | a known-gaps entry now has a channel or no longer exists (forces cleanup) |
| Editor's Picks | two picks share a brand, or a pick has no real photo or no official channel |
| Chain guard | a café name matches the chain list |
| Copy baseline | a local-language tagline has no local script, or equals the English |
| Plausible hours | an open day runs under 1 hour or over 20 hours |
| References | a walk stop, quiz link or suggestion points to a missing café |
| Unique pins | two cafés share both a pin and an address (shared buildings may share a pin) |

A freshness test is intentionally time-dependent: it starts failing when content goes stale, which is the point.

## "Only shrink" lists

When a new bar can't be met by existing content yet, list the current exceptions explicitly in code and test that the list only gets shorter. New content must meet the bar from day one, and old gaps can't hide.
