# Online catalog format 3

Edit campaigns in `config-v3.json`. This is a new wire format, distinct from
the older "v3 client" documented in README-v3.md, which reads format 2.

Campaigns no longer contain a numeric audience age. This catalog describes
the inventory, not users. The absence of that field does not establish anyone's
age, consent, store region or the suitability of every asset for every placement.
The host checks applicable store and creative requirements. Keep the existing
origin, asset integrity, expiry, self-exclusion and paid fallback checks.

Keep `config-v2.json` available for existing parsers requiring an integer on
each campaign. Keep `config-v1.json` available for the independent store card.
Use a higher revision when changing catalog content. Never transfer user data
in catalog URLs.
