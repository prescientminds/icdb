# ICDB — NYC awards, March–December 2026

Research date: 2026-12-26. All four lists were released in 2026:
- **Michelin Guide Northeast Cities 2026** (includes NYC): announced Dec 14, 2026.
- **James Beard Restaurant & Chef Awards 2026**: semifinalists Jan 21, finalists Mar 31, winners Jun 15 (Chicago).
- **Food & Wine Best New Chefs 2026**: announced Sep 15, 2026.
- **NYT 100 Best Restaurants in NYC 2026**: published May 2026 (top 10 revealed May 12). Paywalled; ranks below come from secondary reporting.

Key sources:
- M26 = https://guide.michelin.com/us/en/article/michelin-guide-ceremony/michelin-starred-restaurant-in-northeast-cities-2026 (official 2026 star list)
- M25 = https://guide.michelin.com/us/en/article/michelin-guide-ceremony/all-the-stars-in-the-michelin-guide-to-new-york-city-2025 (official 2025 list, used to diff)
- MPR = https://www.journaldespalaces.com/en/pressrelease-80529-united-states-rewards-gourmet-restaurants-new-three-star-award-leads-michelin-guide-s-2026-northeast-cities-selection.html (copy of Michelin press release: chefs, new Bibs, special awards)
- MLOSS = https://www.yahoo.com/lifestyle/food-drink/articles/2026-nyc-michelin-guide-revealed-152830304.html (lost-star list; the official article does not list losses)
- TO-M = https://www.timeout.com/newyork/news/these-6-nyc-restaurants-just-earned-michelin-stars-for-the-first-time-121526
- JBW = https://www.jamesbeard.org/stories/james-beard-award-winners-2026
- JBN = https://jamesbeard.org/stories/james-beard-awards-restaurant-and-chef-nominees-2026 (finalists)
- JBS = https://www.timeout.com/newyork/news/here-are-the-2026-james-beard-awards-restaurant-and-chef-semifinalists-for-nyc-012126 (NYC semifinalists; official page jamesbeard.org/stories/james-beard-award-semifinalists-2026 did not render names)
- FW = https://investor.wedbush.com/wedbush/article/gnwcq-2026-9-15-food-and-wine-reveals-the-2026-best-new-chefs (Food & Wine press release copy; foodandwine.com page not reached)
- NYT26 = https://secretnyc.co/new-york-times-top-100-nyc-restaurants-2026/ (full 1–100) ; cross-check https://www.timeout.com/newyork/news/the-new-york-times-just-named-this-caribbean-stunner-the-best-restaurant-in-all-of-new-york-051226
- NYT25 = https://secretnyc.co/new-york-times-top-nyc-restaurants-2025/

---

## (A) Changes to existing DB records

### A1. Michelin — true 2026 changes (2025 → 2026)

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_frevo | michelin_stars | 1 | 2 | M26; MPR |
| rest_le_coucou | michelin_stars | 1 | None (lost 2026) | MLOSS; absent from M26, present in M25 |
| rest_shion_69_leonard | michelin_stars | 1 | None (lost 2026) | MLOSS; absent from M26, present in M25 |
| rest_tuome | michelin_stars | 1 | None (lost 2026) | MLOSS; absent from M26, present in M25 |
| rest_cynthia | michelin_stars | None | 1 (new 2026) | M26; MPR; TO-M |
| rest_four_horsemen → chef_nick_curtola | current restaurants | The Four Horsemen | add **I Cavallini** (new 1★ 2026, Williamsburg; "from the folks behind the Four Horsemen") — needs new restaurant record | MPR; TO-M |

Not NYC, but in DB via Dan Barber: **Blue Hill at Stone Barns** (Tarrytown) promoted 2 → 3 stars; holds a Green Star (M26; MPR; MLOSS). There is no Blue Hill at Stone Barns row in rest_nyc.tsv; update wherever that record lives.

### A2. Michelin — DB was already wrong before 2026 (stars held in both M25 and M26, DB says None)

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_saga | michelin_stars | None | 2 | M25; M26 |
| rest_meju | michelin_stars | None | 1 | M25; M26 |
| rest_casa_mono | michelin_stars | None | 1 | M25; M26 |
| rest_café_boulud | michelin_stars | None | 1 (2026 list names it "Café Boulud at Maison Barnes") | M25; M26 |
| rest_sushi_nakazawa | michelin_stars | None | 1 | M25; M26 |
| rest_dirt_candy | michelin_stars | None | 1 | M25; M26 |
| rest_blue_hill | michelin_stars | None | 1 — listed as "Family Meal at Blue Hill"; Michelin's page for it sits at the /restaurant/blue-hill URL, so it's the same Manhattan Blue Hill under a new name | M25; M26; https://guide.michelin.com/en/new-york-state/new-york/restaurant/blue-hill |
| rest_blue_hill | name | Blue Hill | Family Meal at Blue Hill (consider) | same as above |

### A3. Michelin — DB shows stars that neither the 2025 nor 2026 guide lists

I can't date these losses from the two guides alone; they predate 2026.

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_aureole | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_tatiana | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_lilia | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_nobu | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_restaurant_marc_forgione | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_gage_tollner | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_clover_hill | michelin_stars | 1 | None | absent from M25 and M26 |
| rest_momofuku_ko | status | open | **closed** (final service Nov 2023; Kabawa now occupies the space) | https://www.foodrepublic.com/1431212/david-chang-momofuku-ko-restaurant-closing-nyc ; https://evgrieve.com/2023/10/momofuku-ko-is-closing-in-extra-place.html |
| rest_momofuku_ko | michelin_stars | 2 | None (closed) | same as above; absent from M25 |

### A4. Michelin — Bib Gourmand and status (2026 new Bibs touching DB)

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_danji | status | closed | **open** (reopened Dec 2024 at 346 W 52nd St after fire-related closure) | https://blog.resy.com/2024/12/danji-nyc/ |
| rest_danji | bib_gourmand (if tracked) | — | New Bib Gourmand 2026 | MPR; MLOSS |

New 2026 NYC Bibs not in DB: Balera, Bong, Border Town, Sawa, Vato (Brooklyn), Len Len (Manhattan) — MPR. Michelin's article mentions no Green Star for an NYC restaurant.

**Not in DB, worth a row:** the current **Torrisi** (1★ in M25 and M26; NYT 2026 #3). The DB holds only `rest_torrisi_italian_specialties` (closed), the earlier deli-era restaurant. That record and the starred Torrisi are separate restaurants.

### A5. James Beard 2026 — DB chefs/restaurants

Winners (JBW):
| db_id | field | old | new | source URL |
|---|---|---|---|---|
| chef_hooni_kim | awards | — | JBF 2026 **winner**, Best Chef: New York State (Meju) | JBW |
| rest_lei | awards | — | JBF 2026 **winner**, Best New Restaurant | JBW |

Finalists (JBN):
| db_id | field | old | new | source URL |
|---|---|---|---|---|
| chef_fidel_caballero | awards | — | JBF 2026 finalist, Best Chef: NY State (Corima) | JBN |
| chef_ayesha_nurdjaja | awards | — | JBF 2026 finalist, Best Chef: NY State (Shukette) | JBN |
| chef_joshua_pinsky | awards | — | JBF 2026 finalist, Best Chef: NY State (Claud) | JBN |
| rest_the_four_horsemen | awards | — | JBF 2026 finalist, Outstanding Restaurant | JBN |

Semifinalists already in DB (JBS):
| db_id | field | old | new | source URL |
|---|---|---|---|---|
| chef_fariyal_abdullahi | awards | — | 2026 semifinalist, Best Chef: NY State (Hav & Mar) | JBS |
| chef_christophe_bellanca | awards | — | 2026 semifinalist, Best Chef: NY State (Essential by Christophe) | JBS |
| chef_aretah_ettarh | awards | — | 2026 semifinalist, Best Chef: NY State (Gramercy Tavern) | JBS |
| chef_vikas_khanna | awards | — | 2026 semifinalist, Best Chef: NY State (Bungalow) | JBS |
| chef_cheng_lin | awards | — | 2026 semifinalist, Best Chef: NY State (Shōta Omakase) | JBS |
| chef_buddha_lo | awards | — | 2026 semifinalist, Best Chef: NY State (Huso) | JBS |
| chef_mads_refslund | awards | — | 2026 semifinalist, Best Chef: NY State (Ilis) | JBS |
| chef_stefano_secchi | awards | — | 2026 semifinalist, Best Chef: NY State (Rezdôra) | JBS |
| chef_simon_kim | awards | — | 2026 semifinalist, Outstanding Restaurateur (Gracious Hospitality: COTE, Undercote, COQODAQ) | JBS |
| chef_gabriel_kreuther | awards | — | 2026 semifinalist, Outstanding Chef | JBS |
| chef_kwame_onwuachi | awards | — | 2026 semifinalist, Outstanding Chef (Tatiana) | JBS |
| chef_missy_robbins | awards | — | 2026 semifinalist, Outstanding Chef (Lilia) | JBS |
| chef_sunny_lee | awards | — | 2026 semifinalist, Emerging Chef (Sunn's) | JBS |
| chef_eunji_lee | awards | — | 2026 semifinalist, Outstanding Pastry Chef or Baker (Lysée) | JBS |
| rest_via_carota | awards | — | 2026 semifinalist, Outstanding Restaurant | JBS |
| rest_kabawa | awards | — | 2026 semifinalist, Best New Restaurant | JBS |
| rest_sofreh | awards | — | 2026 semifinalist, Outstanding Hospitality | JBS |

No NYC winner in Outstanding Chef, Outstanding Restaurant, Emerging Chef, Outstanding Pastry, Outstanding Restaurateur, Hospitality, Wine, or Bar (winners: Michael Tusk/Quince, Kalaya, Adrian Torres/Maximo, Susan Bae/Moon Rabbit, Dana Street, Providence, Kato, Scotch Lodge — JBW).

### A6. Food & Wine Best New Chefs 2026

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| chef_charlie_mitchell | awards | — | F&W Best New Chef 2026 (Saga) — the only NYC honoree in a class of 14 chefs / 10 restaurants | FW ; https://www.nrn.com/independent-restaurants/food-wine-magazine-names-its-latest-class-of-best-new-chefs- |

### A7. NYT 100 Best (2026) — DB restaurants

**Source caveat:** NYT is paywalled, so ranks come from SecretNYC (full list) and Time Out (top 10). The two disagree on #7–9. SecretNYC has 7 Atomix, 8 Aquavit, 9 Semma. Time Out has Semma at 7, with Aquavit and Atomix both at 8. Both agree on 1–6 and #10.

Top 10 (SecretNYC order): 1 Kabawa, 2 Yamada, 3 Torrisi, 4 Meju, 5 Jean-Georges, 6 Borgo, 7 Atomix, 8 Aquavit, 9 Semma, 10 Mama Lee. DB has Kabawa, Yamada, Meju, Jean-Georges, Atomix, Aquavit, Semma. The current Torrisi is missing from the DB (see A4). Borgo and Mama Lee aren't in the DB either.

Other DB restaurants on the 2026 list (NYT26): Sushi Sho 11, Tatiana 12, Via Carota 13, Claud 15, Aska 16, The Four Horsemen 20, Le Bernardin 21, Sofreh 27, Sunn's 30, The Bar Room at the Modern 32, Estela 34, Penny 35, Lilia 36, Corima 37, Casa Mono 40, Jungsik 41, Saga 43, King 50, Thai Diner 52, Daniel 56, Hellbender 58, Rezdôra 63, Dhamaka 66, Shukette 69, Maison Passerelle 75, Lei 76.

**DB restaurants on the 2025 NYT list that dropped off in 2026** (NYT25 vs NYT26): Bridges, Bungalow, Crown Shy, Frenchette, Gage & Tollner, Gramercy Tavern, The Grill, Jeju Noodle Bar, Koloman, Le Coucou, Sailor, Sushi Noz. (The 2026 entry "The Bar Room at the Modern" is The Modern's bar room and unrelated to The Grill.)

---

## (B) New candidates not in DB

| chef | restaurant | award | stated training stops / mentors | source URLs |
|---|---|---|---|---|
| Kevin Finch (with co-owner Alexa Finch) | arthur (Greenpoint) | Michelin 1★ new 2026 | "alum of San Francisco's celebrated Atelier Crenn" | MPR; TO-M |
| Nick Curtola (in DB) | I Cavallini (Williamsburg) — new restaurant record | Michelin 1★ new 2026 | same team as The Four Horsemen (already in DB) | MPR; TO-M |
| Nadav Greenberg | Or'esh (SoHo; Catch Hospitality Group) | Michelin 1★ new 2026 | none stated | MPR; TO-M; https://secretnyc.co/michelin-guide-2026-northeast-selections-6-nyc-restaurants-first-star/ |
| Eugeniu "Yugin" Zubco | Yūgin (12-seat counter overlooking Central Park) | Michelin 1★ new 2026 | "Masa alum" → candidate lineage edge to rest_masa / Masa Takayama | MPR; TO-M |
| Michele Brogioni | Manhatta (FiDi; Danny Meyer / USHG) | Michelin 1★ new 2026 | none stated | MPR; TO-M |
| Sherry Cardoso (chef already in DB) | Cynthia (West Village) | Michelin 1★ new 2026 | — | TO-M |
| Alexia Duchêne | Le Chêne (West Village) | Michelin Young Chef Award 2026 (Northeast) | Le Taillevent, Frenchie, Passerini (Paris); Fera at Claridge's (Simon Rogan, London); later Datsha Underground (Paris); Fulgurances residency (Brooklyn) | MPR; MLOSS; training: https://galeriemagazine.com/?p=226234 ; https://www.saveur.com/food/the-26-year-old-chef-leading-a-new-wave-of-french-cuisine ; https://www.tipster.io/nyc/insider/le-chene.html |
| Patty Lee (chef); Annie Shi (founder); Matt Turner (wine director) | Lei (Chinatown; already in DB as rest_lei) | JBF 2026 Best New Restaurant winner | none stated | JBW; https://www.timeout.com/newyork/news/chinatowns-james-beard-winning-wine-bar-lives-up-to-the-hype-080326 ; https://www.westsidespirit.com/food-drink/chinatown-hot-spot-is-named-best-new-restaurant-by-james-beard-NN5953953 |
| Giovanni Cervantes and Yvon de Tassigny | Carnitas Ramirez | JBF 2026 finalist, Best Chef: NY State; NYT 2026 #44 | none stated | JBN; NYT26 |
| Rasheeda Purdie | Ramen by Rā | JBF 2026 finalist, Emerging Chef | none stated | JBN |
| (beverage program) | Chambers | JBF 2026 finalist, Outstanding Wine & Other Beverages; NYT 2026 #29 | — | JBN; NYT26 |
| (Major Food Group) | Torrisi (current, 2022–) | Michelin 1★ (2025 & 2026); NYT 2026 #3 | chef not verified from a source in this pass | M25; M26; NYT26 |
| — | Borgo | NYT 2026 #6 | — | NYT26 |
| — | Mama Lee | NYT 2026 #10 | — | NYT26 |

Other newly *starred* NYC restaurants not in DB: only the six above (arthur, I Cavallini, Or'esh, Yūgin, Manhatta, Cynthia). Cynthia is already in the DB. Longstanding starred NYC restaurants absent from the DB (held stars in both years): César (2★), Bar Miller, bōm, Francie, Kosaka, La Bastide by Andrea Calstier (North Salem, not NYC), Le Pavillon, Noda, Restaurant Yuu, Sixty Three Clinton, Tempura Matsui, Torien, Torrisi, YingTao, Yoshino — all 1★ unless noted (M26).

## Open items / unverified
- Michelin's official article lists no lost stars; the five losses (Icca, Le Coucou, Shion 69 Leonard, Shmoné, Tuome) come from secondary reporting (MLOSS) and match the M25→M26 diff. Icca and Shmoné aren't in the DB.
- NYT #7–9 order is contested between the two secondary sources (see A7).
- Food & Wine's own page wasn't reached; the honoree list comes from the press-release copy (FW).
- Bib Gourmand status for existing DB restaurants was checked only against the 2026 *new* Bibs. The full 78-restaurant NYC Bib list was not pulled.
