# ICDB — LA / California awards, March–December 2026

Researched 2026-12-26. Every guide in scope was released in 2026:
- Michelin Guide California 2026 ceremony: June 24, 2026 (San Diego). Mid-year LA additions to the guide (no stars) came out in March and May 2026.
- James Beard Restaurant & Chef Awards 2026: semifinalists Jan 21, nominees (finalists) spring, winners June 15, 2026 (Chicago).
- Food & Wine Best New Chefs 2026: announced Sept 15, 2026.
- LA Times 101 Best Restaurants 2026 (Bill Addison and Jenn Harris): published Oct 23, 2026. Read in full from latimes.com.

Key sources (cited by short name in the tables):
- **MICH26** = https://guide.michelin.com/us/en/article/michelin-guide-ceremony/guide-michelin-california (complete 2026 star list, parsed from raw HTML)
- **MICH25** = https://guide.michelin.com/us/en/article/michelin-guide-ceremony/michelin-guide-california-stars-green-stars (complete 2025 star list, used as the baseline)
- **MICHPR** = https://www.michelin.com/en/publications/products-and-services/the-michelin-guide-california-2026 (press release: new stars with inspector notes, new Green Stars, special awards)
- **MICHBIB** = https://guide.michelin.com/us/en/article/michelin-guide-ceremony/california-s-most-affordable-restaurants-in-2026 (complete 2026 Bib Gourmand list)
- **LAMAG** = https://lamag.com/food/michelin-guide-california-ceremony-los-angeles-restaurant-winners/ (LA gains and losses)
- **JBFW** = https://www.jamesbeard.org/stories/james-beard-award-winners-2026
- **JBFN** = https://www.jamesbeard.org/stories/james-beard-awards-restaurant-and-chef-nominees-2026 (finalists)
- **JBFS** = https://www.jamesbeard.org/stories/james-beard-award-semifinalists-2026
- **TOJBF** = https://www.timeout.com/los-angeles/news/these-california-restaurants-just-earned-james-beard-awards-061626 (also lists the non-competition honors)
- **NRN-FW** = https://www.nrn.com/independent-restaurants/food-wine-magazine-names-its-latest-class-of-best-new-chefs- (foodandwine.com blocks automated fetches, so this trade report stands in for it)
- **LAT26** = https://www.latimes.com/food/list/101-best-restaurants-los-angeles (2026 list; ranks come from the page's JSON-LD ItemList, which runs in reverse, and match the visible "1. Lielle … 28. Baby Bistro" headings)
- **LAT25** = https://www.latimes.com/food/list/101-best-restaurants-los-angeles-2025 (baseline)

---

## (A) Changes to existing DB records

### A1. Michelin stars: changes made in the 2026 guide (2025 → 2026)

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_kato | michelin_stars | 1 | 2 | MICH26; MICHPR ("Kato in Los Angeles is promoted to Two MICHELIN Stars") |
| rest_seline | michelin_stars | None | 1 (new 2026) | MICH26; MICHPR |
| rest_lielle | michelin_stars | None | 1 (new 2026) | MICH26; MICHPR; LAMAG |
| rest_morihiro | michelin_stars | 1 | None (lost 2026, after the move from Atwater Village to Echo Park) | LAMAG; on MICH25, absent from MICH26 |
| rest_camphor | michelin_stars | 1 | None (lost 2026) | LAMAG; on MICH25, absent from MICH26 |
| rest_gwen | michelin_stars | 1 | None (lost 2026) | on MICH25, absent from MICH26; the Michelin listing is still live with no distinction: https://guide.michelin.com/us/en/california/los-angeles/restaurant/gwen |
| rest_gucci_osteria_bh | michelin_stars | 1 | None (lost 2026) | on MICH25, absent from MICH26 |
| rest_knife_pleat | michelin_stars | 1 | None (lost 2026) | on MICH25 (Costa Mesa), absent from MICH26 |

Also unstarred in 2026, with no DB change because the DB already has None: **715** (rest_715; LAMAG names it) and **Shibumi** (rest_shibumi; on MICH25, absent from MICH26).

Gwen, Gucci Osteria and Knife Pleat rest only on their absence from Michelin's complete starred list. No press story I found names them. The list is complete and was parsed from raw HTML, so I'd call the evidence strong. It still counts as evidence by absence.

### A2. Michelin stars: DB values that were already stale before 2026

None of these appear as starred on either the complete 2025 list or the complete 2026 list. These are not 2026 events. Either the DB recorded older or peak stars, or the star was lost in an earlier year. The coordinator should decide whether `michelin_stars` means current or historical before applying them.

| db_id | field | old | new (current per 2026 guide) | source URL |
|---|---|---|---|---|
| rest_nnaka | michelin_stars | 2 | 1 (n/naka is listed under One Star in both 2025 and 2026) | MICH26; MICH25 |
| rest_silvers_omakase | michelin_stars | None | 1 (Santa Barbara; One Star in both 2025 and 2026) | MICH26; MICH25 |
| rest_spago | michelin_stars | 2 | None | absent from MICH25 and MICH26 |
| rest_nsoto | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_pasjoli | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_bavel | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_hatchet_hall | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_cut | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_republique | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_felix | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_le_comptoir | michelin_stars | 1 | None | absent from MICH25 and MICH26 (MICH25's "Le Comptoir at Bar Crenn" is a different restaurant, in SF) |
| rest_sushi_ginza_onodera | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_uka | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_shunji | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_sushi_zo | michelin_stars | 1 | None | absent from MICH25 and MICH26 |
| rest_sushi_zo_dtla | michelin_stars | 1 | None | absent from MICH25 and MICH26 |

Starred DB values confirmed unchanged for 2026: Providence 3, Somni 3, Hayato 2, Vespertine 2, Mélisse 2, and One Star for Citrin, Heritage, Holbox, Kali, Meteora, Mori Nozomi, Nozawa Bar, Orsa & Winston, Osteria Mozza, Pasta|Bar, Restaurant Ki, Shin Sushi, Sushi Inaba and Sushi Kaneyoshi (MICH26). The Bay Area and Napa entries (French Laundry 3, Benu 3) also hold. Terra (St. Helena, DB 1) is absent from both lists, so it belongs to the same stale category as A2.

### A3. Green Stars and Bib Gourmand (the DB has no field for either; add them if wanted)

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| rest_lapaba | michelin_bib | — | Bib Gourmand, new 2026 (added to the guide in March 2026) | MICHBIB; https://www.timeout.com/los-angeles/news/these-six-l-a-restaurants-were-just-added-to-the-michelin-guide-032626 |
| rest_jon_vinnys, rest_kismet, rest_komal, rest_pine_crane, rest_pizzana, rest_pizzeria_bianco, rest_pizzeria_mozza, rest_rasarumah, rest_factory_kitchen, rest_tsubaki, rest_vin_folk, rest_rocios_mexican_kitchen | michelin_bib | — | Bib Gourmand (holding in 2026; not new this year) | MICHBIB |
| rest_electric_bleu, rest_lielle, rest_the_mulberry | michelin_status | — | added to the Michelin Guide selection, May 2026 (Lielle then earned a star) | https://www.timeout.com/los-angeles/news/these-11-l-a-restaurants-were-just-added-to-the-michelin-guide-052026 |

Green Stars: the three new 2026 Green Stars all went outside LA: Monte's (Santa Barbara), Sierra Mar (Big Sur) and Six Test Kitchen (Paso Robles) (MICHPR). The 2026 total is 18. I found no 2026 page that lists every Green Star by name. The LA Green Stars in 2025 were Providence, Vespertine, Osteria Mozza, Chi Spacca and Heritage (MICH25), and I could not confirm whether each one kept it in 2026.

### A4. James Beard Awards 2026: DB chefs and restaurants

| db_id | field | old | new | source URL |
|---|---|---|---|---|
| chef_dave_beran / rest_seline | jbf_award | — | **WINNER**, Best Chef: California 2026 | JBFW |
| rest_providence (chef_michael_cimarusti) | jbf_award | — | **WINNER**, Outstanding Hospitality 2026 | JBFW |
| rest_kato (chef_jon_yao) | jbf_award | — | **WINNER**, Outstanding Wine and Other Beverages Program 2026 | JBFW |
| chef_nancy_silverton | jbf_award | — | Lifetime Achievement Award 2026 (non-competition) | TOJBF; also https://www.aol.com/news/nancy-silverton-receive-james-beard-201803625.html |
| chef_gilberto_cetina / rest_holbox | jbf_award | — | Finalist, Outstanding Chef 2026 | JBFN |
| chef_niki_nakayama / rest_nnaka | jbf_award | — | Finalist, Outstanding Chef 2026 | JBFN |
| chef_fatima_juarez / rest_komal | jbf_award | — | Finalist, Emerging Chef 2026 | JBFN |
| rest_restaurant_ki (chef_ki_kim) | jbf_award | — | Finalist, Best New Restaurant 2026 | JBFN |
| chef_kwang_uh / rest_baroo | jbf_award | — | Finalist, Best Chef: California 2026 | JBFN |
| chef_brian_dunsmoor | jbf_award | — | Semifinalist, Best Chef: California 2026 | JBFS |
| chef_sarah_hymanson, chef_sara_kramer / rest_kismet | jbf_award | — | Semifinalists, Best Chef: California 2026 | JBFS |
| chef_charles_namba / rest_camelia | jbf_award | — | Semifinalist, Best Chef: California 2026 | JBFS |
| chef_josé_olmedo_carles_rojas / rest_si_mon | jbf_award | — | Semifinalist, Emerging Chef 2026 | JBFS |
| rest_antico_nuovo (chef_chad_colby) | jbf_award | — | Semifinalist, Outstanding Restaurant 2026 | JBFS |
| rest_rvr (chef_travis_lett) | jbf_award | — | Semifinalist, Best New Restaurant 2026 | JBFS |
| rest_found_oyster, rest_rasarumah | jbf_award | — | Semifinalist, Outstanding Restaurateur 2026 (Holly Fox and Adam Weisblatt, Last Word Hospitality) | JBFS |

No LA chef won a national chef category. The other California national winners were Michael Tusk (Quince, SF), who won Outstanding Chef and is not in the DB, and Kevin Diedrich (Pacific Cocktail Haven, SF), who won Outstanding Professional in Cocktail Service, a beverage award (JBFW). Pastry: Hannah Ziskin (Quarter Sheets, LA) reached the semifinals for Outstanding Pastry Chef or Baker (JBFS). No California finalist appeared in that category (JBFN).

### A5. LA Times 101, 2026: DB restaurants

The 2026 top 10 (LAT26): 1 Lielle, 2 Kato, 3 Holbox, 4 Dunsmoor, 5 Baroo, 6 n/naka, 7 Hayato, 8 Providence, 9 Morihiro, 10 Alta Adams. Every one is a DB restaurant. The list has 29 new additions and two Hall of Fame inductees.

DB restaurants on the 2025 list that dropped off in 2026 (LAT25 vs LAT26):

| db_id | field | old (2025 rank) | new (2026) | source URL |
|---|---|---|---|---|
| rest_somni | latimes_101 | #50 | off the list | LAT25; LAT26 (a third-party blog says the critics could not book a table during the evaluation period; unverified: https://joinpearl.co/blogs/why-is-somni-missing-from-the-la-times-2026-101-best-restaurants) |
| rest_vin_folk | latimes_101 | #31 | off | LAT25; LAT26 |
| rest_si_mon | latimes_101 | #52 | off | LAT25; LAT26 |
| rest_pizzeria_bianco | latimes_101 | #68 | off | LAT25; LAT26 |
| rest_pine_crane | latimes_101 | #76 | off | LAT25; LAT26 |

Big moves for DB restaurants (2025 → 2026): Lielle new at #1. Holbox #3 (in 2025 it ranked under its host, Mercado La Paloma, at #1). Alta Adams 44 → 10. Henrietta new at #15. Komal new at #20. Broken Spanish Comedor new at #18. Electric Bleu new at #30. Baby Bistro 51 → 28. Destroyer 14 → 42. Bavel 16 → 34. RVR 38 → 69. Cosetta 60 → 85. Tsubaki 37 → 58. Re-entries: Sqirl #75 (the critics' "restaurant that redefined breakfast", now serving dinner), Jade Rabbit #100, Holy Basil (Santa Monica) #46, A Tí #53 and Wilde's #60. On both lists under names the matcher missed: Saffy's (#28 → #32) and Sushi Inaba (listed as "Sushi I-Naba", #30 → #39). The full 2026 rank file is at `/private/tmp/claude-501/s/625228143360/scratchpad/icdb/dl/r26.tsv` (2025: `r25.tsv`).

---

## (B) New candidates not in the DB

| chef | restaurant | award | stated training stops / mentors | source URLs |
|---|---|---|---|---|
| Brian Baik | Corridor 109 (Melrose Hill, LA) | Michelin One Star, new 2026 | Eleven Madison Park; Bouley; Chef's Table at Brooklyn Fare; Sushi Noz (all NYC). His parents founded Kobawoo House (Koreatown, 1983) | MICHPR; https://blog.resy.com/2025/12/corridor-109/; https://lamag.com/food/chef-favorites-corridor-109-brian-baik-august-2026-l/ |
| Hayato Kojima | KOJIMA (Sawtelle, West LA) | Michelin One Star, new 2026 | Previously ran Nishi-Ogikubo Hayato (Tokyo, now closed) | MICHPR; https://www.timeout.com/los-angeles/restaurants/kojima |
| Derek Wilcox | Miura (Beverly Hills, former Urasawa space at Two Rodeo) | Michelin One Star, new 2026 | Trained at Kikunoi (Kyoto) and Sushi Aoki (Ginza); opened Shoji at 69 Leonard (NYC). Mentors not named | MICHPR; https://pen-online.com/food/derek-wilcox-the-american-shokunin/ |
| Anna Sonenshein & Niki Vahle | Little Fish Melrose Hill (LA) | Michelin Young Chef Award 2026; Bib Gourmand, new 2026; LA Times 101 #29 | The two met working at **Son of a Gun** (DB: rest_son_of_a_gun, Shook/Dotolo) in 2018 | MICHPR; MICHBIB; https://guide.michelin.com/ca/en/article/michelin-guide-ceremony/meet-california-s-2026-young-chefs-of-the-year-anna-sonenshein-and-niki-vahle; LAT26 |
| Melissa López | Barra Santos (LA) | Food & Wine Best New Chef 2026; LA Times 101 #80 | None stated in available sources (foodandwine.com profile could not be fetched) | NRN-FW; LAT26 |
| John Wesley | Kiln (San Francisco; Michelin Two Stars) | Food & Wine Best New Chef 2026 | None stated in available sources | NRN-FW; MICH26 |
| Andrew & Michelle Muñoz | Moo's Craft Barbecue (Lincoln Heights) | JBF semifinalist, Best Chef: California 2026; Bib Gourmand; LA Times 101 #51 | None researched | JBFS; MICHBIB; LAT26 |
| Hannah Ziskin | Quarter Sheets (Echo Park) | JBF semifinalist, Outstanding Pastry Chef or Baker 2026; Bib Gourmand; LA Times 101 #19 | None researched | JBFS; MICHBIB; LAT26 |
| Damián Diaz & Othón Nolasco | No Us Without You LA (nonprofit) | JBF Humanitarians of the Year 2026 (non-competition) | n/a | TOJBF |

**Other LA restaurants new to the Michelin Guide in 2026 (no star or Bib):**
- March 2026: Firstborn, Zira Uzbek Kitchen.
- May 2026: Alto, Casa Leo (chef Joshua Whigham), Good Alley, Lynx (a 2026 Bib), Sonoratown (a 2026 Bib), Sora Craft Kitchen.
- The other new LA Bibs: Little Fish Melrose Hill and Lugya'h.

Sources: the two Time Out URLs in A3, and MICHBIB.

**Gaps:**
- Food & Wine 2026 training details: foodandwine.com refused the fetch, and the session's web-search budget ran out before I could look for another source on López's prior kitchens.
- A by-name 2026 Green Star list.
