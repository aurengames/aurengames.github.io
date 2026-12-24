# Trap Hell web pages

Static pages for the game: privacy policy, Turkish privacy notice, support. No scripts, cookies or trackers.

- `privacy/` English privacy policy (the address given to the stores and the game)
- `tr/privacy/` Turkish policy and KVKK notice
- `support/` support and reporting an ad

Do not publish while any `<mark>[...]</mark>` placeholder remains: `grep -rn "<mark>" --include=*.html .` must print nothing.
