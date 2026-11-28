# City profile: Hong Kong

Built from the 香港咖啡圖鑑 (Hong Kong Specialty Coffee Atlas) audits of November 2026.

## Basics
- Languages: Traditional Chinese (Hong Kong vocabulary) and English. Both must state the same facts; Mainland terms are avoided.
- Time zone: Asia/Hong_Kong. Late bars may close after midnight; enter those as next-day closes.

## Open address data
- **HK Government Address Lookup Service (ALS)**, DATA.GOV.HK open data — coordinates may be stored.
- `curl -s -H "Accept: application/json" "https://www.als.gov.hk/lookup?q=<url-encoded address>&n=1"` → `SuggestedAddress[0].Address.PremisesAddress.GeospatialInformation.Latitude/Longitude`.
- Treat `ValidationInformation.Score` below ~60, or a street-level match (building number not yours), as approximate. Move a pin only where ALS and the map platform agree within ~120 m.

## Chains to exclude
- Global/regional: Starbucks, Pacific Coffee, McCafé, Costa, Pret, Tim Hortons, Peet's, Lavazza, Caffè Nero, Coffee Bean & Tea Leaf, Dunkin', Gloria Jean's.
- Mainland China expansion chains: Luckin, Cotti, NOWWA, KCOFFEE, M Stand, Manner, Lucky Cup, Seesaw, Grid Coffee, Flash Coffee.
- Conglomerate-owned: Blue Bottle (Nestlé).
- Owner decision needed (large but not conglomerate-owned): The Coffee Academïcs ("48 stores across Asia"), % Arabica, Elephant Grounds, Omotesando Koffee, Café Kitsuné.
- Match chain names as whole words in search ("coffee beans" must not trip "Coffee Bean").

## Geography
- Regions: Hong Kong Island, Kowloon, New Territories & Outlying Islands; 38 districts in the original app.
- Directions use MTR exits, trams ("ding ding"), Light Rail, the Mid-Levels escalator and ferry piers.
- Legitimately thin: Lamma, Peng Chau, Cheung Chau.

## Sources of evidence
- Mall directories: Harbour City, Pacific Place, K11 MUSEA, Taikoo Place, Lee Gardens, Cityplaza, PopCorn, AIRSIDE, HKIA.
- Press: Time Out Hong Kong, HK01, SCMP, The Standard, Localiiz, Tatler Asia.
- Reviews: OpenRice (dated pages only; often blocks automated fetching).
- Competitions: SCAHK (Hong Kong championships), World Coffee Championships (wcc.coffee), World AeroPress Championship.

## Local notes
- Many "verified" Instagram handles in early catalogs were invented; sweep all of them.
- Several brands (Fineprint, nodi, NOC, Cupping Room, sensory ZERO) run 7–11 branches each; the branch rule matters here.
- Industrial-building cafés (Kwun Tong, Kwai Chung, Chai Wan) close and move often — re-check them first.
