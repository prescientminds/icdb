# ICDB findings, pass 2 (run 2026-12-26)

**Method and limits.** Status checks used the Michelin Guide restaurant page (WebFetch, read 2026-12-26) first, then the restaurant's own site, then web search. A Michelin page that lists current hours with no closure notice is recorded as "open (Michelin listing)". That shows Michelin has not delisted the restaurant. It does not prove a December 2026 service. The shared WebSearch budget ran out after about 22 searches by this agent. Job 2 was finished with direct page fetches only, so several suspect rows stay unresolved. latimes.com refuses this agent's fetcher; where the LA Times closures list is cited, the citation comes from the earlier pass (`findings_la_status.md`).

Skipped as already confirmed open (per the brief): Per Se, Eleven Madison Park, Gramercy Tavern, Marea, Casa Mono, The Modern, Atomix, Masa, Carbone, Sushi Nakazawa, Saga, Estela, Hav & Mar, Le Bernardin. Also skipped because `findings_nyc_status.md` already covered them: Chef's Table at Brooklyn Fare (open, chef changed), Cote (open), Huso (moved to 323 Greenwich St, see that file), Atera (open, Emborg left Dec 2026).

## (A) Restaurant status

| db_id | name | verdict | source URL |
|---|---|---|---|
| rest_terra | Terra (St. Helena) | **closed 2018**: final service Sat June 2, 2018, on the eve of its 30th anniversary. DB has it open with 1 star | https://preview-prod.w.sfchronicle.com/food/article/Wine-Country-institution-Terra-to-close-after-35-12951679.php (SF Chronicle, 2018); https://www.gayot.com/restaurant/san-francisco-napa-sonoma-carmel-valley-closings-of-the-decade/ (Jan 2020, lists "Terra (2018)"); Michelin US page 404 |
| rest_saddle_peak_lodge | Saddle Peak Lodge | **ambiguous**. Own site is live ("dinner nightly, brunch Sundays", booking widget) with no closure notice. The Michelin US/EN page now returns 404, and a MapQuest listing says "Closed" with no date. No closure report found. Change nothing | https://www.saddlepeaklodge.com/ (read 2026-12-26); https://guide.michelin.com/us/en/california/calabasas/restaurant/saddle-peak-lodge (404, 2026-12-26) |
| rest_french_laundry | The French Laundry | open (Michelin listing, 3 stars) | https://guide.michelin.com/us/en/california/yountville/restaurant/the-french-laundry |
| rest_jungsik | Jungsik | open (Michelin listing, 3 stars, 2 Harrison St) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/jungsik |
| rest_benu | Benu | open (Michelin listing, 3 stars) | https://guide.michelin.com/us/en/california/san-francisco/restaurant/benu |
| rest_daniel | Daniel | open (Michelin listing, 1 star) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/daniel |
| rest_chez_panisse | Chez Panisse | open (Michelin listing, booking link) | https://guide.michelin.com/us/en/california/berkeley/restaurant/chez-panisse |
| rest_poppy_seed | Poppy & Seed | open (Michelin listing, booking link) | https://guide.michelin.com/en/california/us-anaheim/restaurant/poppy-seed |
| rest_ryugin | Ryugin (Tokyo) | open (Michelin listing, 3 stars, Tokyo Midtown Hibiya 7F) | https://guide.michelin.com/hk/en/tokyo-region/tokyo/restaurant/ryugin-1194232 |
| rest_betsy | Betsy (Altadena) | open. Bernee survived the Eaton Fire and reopened as Betsy in Aug 2025; LA Times reviewed it in Jan 2026; own site links Resy | https://abc7.com/post/altadena-restaurant-bernee-reopens-betsy-new-name-purpose-8-months-eaton-fire/17677694/ (2025); https://www.aol.com/news/two-altadena-restaurants-bring-light-153601257.html (LAT syndication, ~2026-01-02); https://www.betsyaltadena.com/ |
| rest_silvers_omakase | Silvers Omakase | open (Michelin listing, star icon) | https://guide.michelin.com/en/california/santa-barbara/restaurant/silvers-omakase |
| rest_maison_lenotre | Maison Lenôtre (Paris) | open. Taking holiday orders; products "disponible jusqu'au 31/12/2026" | https://www.lenotre.com/ (read 2026-12-26) |
| rest_flour_water | Flour + Water | open (Michelin listing, daily hours) | https://guide.michelin.com/us/en/california/san-francisco/restaurant/flour-water |
| rest_rocios_mexican_kitchen | Rocio's Mexican Kitchen | open (Michelin listing, Bib Gourmand, daily 9–9) | https://guide.michelin.com/en/california/bell-gardens/restaurant/rocio-s-mexican-kitchen |
| rest_atelier_crenn | Atelier Crenn | open (Michelin listing, 3 stars) | https://guide.michelin.com/us/en/california/san-francisco/restaurant/atelier-crenn |
| rest_kiln | Kiln (SF) | open (Michelin listing, 2 stars, 149 Fell St) | https://guide.michelin.com/en/california/san-francisco/restaurant/kiln-1210355 |
| rest_jeangeorges | Jean-Georges | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/jean-georges |
| rest_café_boulud | Café Boulud | open (Michelin listing, 1 star) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/cafe-boulud |
| rest_aquavit | Aquavit | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/aquavit |
| rest_crown_shy | Crown Shy | open (Michelin listing, 1 star) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/crown-shy |
| rest_gabriel_kreuther | Gabriel Kreuther | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/gabriel-kreuther |
| rest_dirt_candy | Dirt Candy | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/dirt-candy |
| rest_kochi | Kochi | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/kochi |
| rest_mari | Mari | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/mari |
| rest_meju | Meju | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/meju |
| rest_noksu | Noksu | open. Own site claims Michelin stars for 2024, 2025 and 2026. See the chef note in B | https://www.noksunyc.com/ ; https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/noksu |
| rest_rezdora | Rezdora | open. Own site live with a booking form and no closure notice; a social post marks the 7th anniversary on May 10, 2026. The Michelin page at the plain slug 404s, and the site says "2021-2025 Michelin Star", so the star may have lapsed for 2026 (unverified) | https://www.rezdora.nyc/ (read 2026-12-26); https://www.nyctourism.com/places/rezdora |
| rest_corima | Corima | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/corima |
| rest_jeju_noodle_bar | Jeju Noodle Bar | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/jeju-noodle-bar |
| rest_jua | JUA | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/jua |
| rest_bridges | Bridges | open (Michelin listing, 1 star, 9 Chatham Sq) | https://guide.michelin.com/en/new-york-state/new-york/restaurant/bridges-1216261 |
| rest_the_four_horsemen | The Four Horsemen | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/the-four-horsemen |
| rest_yamada | Yamada | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/yamada |
| rest_oiji_mi | Oiji Mi | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/oiji-mi |
| rest_oxomoco | Oxomoco | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/oxomoco |
| rest_sushi_sho | Sushi Sho | open (Michelin listing, 3 stars, 3 E. 41st St) | https://guide.michelin.com/en/new-york-state/new-york/restaurant/sushi-sho-1213976 |
| rest_blue_hill | Blue Hill | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/blue-hill |
| rest_semma | Semma | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/semma |
| rest_labeille | l'abeille | open (Michelin listing, 1 star, 412 Greenwich St). A Feb 2024 Tribeca Citizen reader asked whether it had closed; no closure followed in the record | https://guide.michelin.com/en/new-york-state/new-york/restaurant/l%E2%80%99abeille |
| rest_muku | Muku | open (Michelin listing, 412 Greenwich St) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/muku |
| rest_shota_omakase | Shota Omakase | open (Michelin listing, booking link) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/shota-omakase |
| rest_joo_ok | Joo Ok | open (Michelin listing, 2 stars) | https://guide.michelin.com/en/new-york-state/new-york/restaurant/joo-ok-1214822 |
| rest_tsukimi | Tsukimi | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/tsukimi |
| rest_joji | Joji | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/joji |
| rest_cynthia | Cynthia | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/cynthia |
| rest_aska | Aska | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/aska |
| rest_odo | Odo | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/odo |
| rest_sushi_noz | Sushi Noz | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/sushi-noz |
| rest_noz_17 | Noz 17 | open (Michelin listing, 458 W. 17th St) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/noz17 |
| rest_essential_by_christophe | Essential by Christophe | open (Michelin listing, booking link) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/essential-by-christophe |
| rest_frevo | Frevo | open (Michelin listing; page shows 2 stars, matching the DB) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/frevo |
| rest_arthur | arthur | open (Michelin listing, 132 Franklin St, Brooklyn) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/arthur |
| rest_yūgin | Yūgin | open (Michelin listing, 767 5th Ave) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/yugin |
| rest_oresh | Or'esh | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/or-esh |
| rest_manhatta | Manhatta | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/manhatta |
| rest_torrisi | Torrisi | open (Michelin listing) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/torrisi |
| rest_cesar | César | open (Michelin listing, 2 stars) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/cesar |
| rest_i_cavallini | I Cavallini | open (Michelin listing, Brooklyn) | https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/i-cavallini |

## (B) Suspect rows

| claim (DB stop) | verdict | correct fact if refuted | source URL |
|---|---|---|---|
| Vikas Khanna apprenticed at Daniel under Boulud (stop_885) | **unresolved** | Wikipedia names only Salaam Bombay and The Café at the Rubin Museum before Junoon. It does not mention Daniel, and silence is not refutation. Needs a primary bio | https://en.wikipedia.org/wiki/Vikas_Khanna |
| Dae Kim cooked at Daniel (stop_873) and Atomix (stop_874) | **unresolved** | No bio found; Noksu's site and Michelin page name neither him nor his past kitchens. Side flag: Michelin's Noksu page names **Aaron Chang** as the chef leading the kitchen, while the DB has Dae Kim as current Chef/Owner (stop_875). Check this before the next pass | https://www.noksunyc.com/ ; https://guide.michelin.com/us/en/new-york-state/new-york/restaurant/noksu |
| Marc Forgione was Chef de Cuisine at BLT Steak (stop_952) | **refuted** | He was **sous chef at BLT Steak** and later **chef de cuisine at BLT Prime**; he also helped open BLT Fish and BLT Market and became BLT Restaurant Group corporate chef. Mentor Laurent Tourondel is correct | https://en.wikipedia.org/wiki/Marc_Forgione |
| Mattia Agazzi cooked at Blue by Alain Ducasse (stop_757) | **refuted** | The Ducasse stint was at **Alain Ducasse au Plaza Athénée, Paris**. The stop's own note already says so; the restaurant_id is wrong | https://www.finedininglovers.com/experts/mattia-agazzi |
| Mattia Agazzi cooked at Osteria Francescana (stop_758) | **confirmed** | The interview at Francescana "led first to a job there", so it was a real stint. Keep the row | https://www.finedininglovers.com/experts/mattia-agazzi |
| Agazzi, current role (context) | new info | Gucci Osteria BH closed Nov 2025. He will lead "The Supper Club" at the Beverly Hills Hotel (LAmag, 2026-09-01; no opening date given) | https://lamag.com/food/gucci-osterias-chef-mattia-agazzi-will-helm-the-beverly-hills-hotels-new-supper-club/ |
| Ilan Hall, Aureole cook under Charlie Palmer (stop_608): job or CIA externship? | **unresolved** | Wikipedia doesn't mention Aureole; it confirms CIA training and line cook at Casa Mono. No source found either way on the externship question | https://en.wikipedia.org/wiki/Ilan_Hall |
| Nozomi Mori trained under Takamichi Arai at Moto Azabu (stop_191 mentor) | **unresolved** | Time Out confirms a "formative half-decade at Moto Azabu" where the older chefs "taught her everything", then a brief 2023 stint at Sushi Ginza Onodera. It names no mentor, and morinozomi.com names none either. The Moto Azabu stint itself is confirmed; the Arai mentor link is not | https://www.timeout.com/los-angeles/news/meet-the-rare-female-sushi-chef-behind-one-of-l-a-s-best-new-omakases-062624 (2024-06-26) |
| Walter Manzke trained at Daniel under Boulud (stop_324) | **unresolved (leans refuted)** | His LA Food Bank Chef's Circle bio lists Pinot Bistro (sous), a European sabbatical ending in a year at Ducasse's Louis XV in Monaco, five years as Patina CdC, Carmel (Bouchée, Cantinetta Luca, L'Auberge), Bastide and Church & State. It doesn't mention Daniel or New York. If the row stays, Louis XV/Ducasse is the documented stage it may be confused with | https://www.lafoodbank.org/programs/chefs-circle/walter-manzke/ |
| Brian Dunsmoor trained under Hugh Acheson at Five & Ten (stop_400) | **unresolved** | Fine Dining Lovers says he is "from the South" but names no pre-LA kitchen. No source found for Five & Ten | https://www.finedininglovers.com/explore/articles/brian-dunsmoor-practice-of-precision |
| Fat + Flour (rest_fat_flour): which location, is the GCM stall closed? | **unresolved on location; GCM closure reported** | The DB row gives no address, and its neighborhood is "Highland Park", which matches neither location the earlier pass found: Grand Central Market (closed May 2026, per the LA Times 2026 closures list) and Culver City (still open). fatandflour.com doesn't resolve. If the row means GCM, mark it closed 2026; if it means the brand, keep it open and fix the neighborhood | https://www.latimes.com/food/story/2026-12-19/102-los-angeles-restaurant-bar-closures-in-2026 (2026-12-19; cited by the earlier pass, not readable by this agent) |
| Pasta\|Bar (Encino): still operating? | **confirmed** | Michelin listing at 16101 Ventura Blvd Ste 250 with Wed–Sun hours and a star; it is on the June 2026 California star list per the earlier pass. pastabarla.com has lapsed, so the web presence moved | https://guide.michelin.com/us/en/california/encino/restaurant/pasta-bar |
| Antico Nuovo: still operating? | **ambiguous** | Michelin lists it at 4653 Beverly Blvd, daily 5:30–10, with no closure notice, and it was a 2026 JBF Outstanding Restaurant semifinalist. anticonuovo.com now redirects to a domain-for-sale page. No closure report found. Change nothing | https://guide.michelin.com/us/en/california/los-angeles/restaurant/antico-nuovo |

## Recommended DB changes (only where the evidence is firm)
1. rest_terra: status closed, close_year 2018.
2. stop_952 (Forgione): change to rest_blt_steak "Sous Chef", and add a BLT Prime stop as "Chef de Cuisine" (mentor Tourondel).
3. stop_757 (Agazzi): repoint from rest_blue_by_alain_ducasse to Alain Ducasse au Plaza Athénée (Paris).
4. Everything else in B stays as is until a primary source turns up. Flag Noksu's chef (Aaron Chang on Michelin vs Dae Kim in DB) for the next pass.
