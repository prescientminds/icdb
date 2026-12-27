# ICDB — LA / California status audit (changes since ~March 2026)

Audit date: 2026-12-26. Scope: `rest_la.tsv` (266 rows, 204 marked open) and the 168 chefs whose current restaurant is in that file.

**Coverage caveat.** The session's shared web-search budget ran out partway through this audit. After that I worked only from direct page fetches: the restaurants' own homepages (67 curled), Michelin Guide list pages, and dated articles I already had URLs for. Eater LA and latimes.com both refuse automated fetches. The LA Times year-end list was therefore read through a syndicated copy (chilichili.net), and its URL is cited as the primary source. Spot checks on the ~40 prominent restaurants are complete for homepages and Michelin status. Per-restaurant news searches stopped at roughly 15 restaurants. Restaurants that were not individually checked are **unverified**. They have not been confirmed open.

Key roundup sources:
- LA Times, "102 Los Angeles restaurant and bar closures in 2026" (2026-12-19): https://www.latimes.com/food/story/2026-12-19/102-los-angeles-restaurant-bar-closures-in-2026 (read through the syndicated copy https://www.chilichili.net/534415/102-los-angeles-restaurant-and-bar-closures-in-2026/)
- Michelin Guide, current California starred list (fetched 2026-12-26): https://guide.michelin.com/us/en/california/restaurants/all-starred and /page/2. LA subset: https://guide.michelin.com/us/en/california/us-los-angeles/restaurants/all-starred

---

## (A) Restaurant status changes

| db_id | name | change | year | source URL (date) |
|---|---|---|---|---|
| rest_connie_teds | Connie & Ted's | closed (July 1) | 2026 | https://www.timeout.com/los-angeles/news/its-official-connie-and-teds-is-closing-after-13-years-062226 (2026-06-22); https://whatnow.com/?p=422928 (2026-07-31) |
| rest_88_club | 88 Club | closed. The space was rebranded as **Tiger Tiger** around Sept 2026, after Mei Lin left in April | 2026 | LA Times list (2026-12-19) above; https://simonmashian.com/blog/beverly-hills-buzziest-new-restaurant-didnt-make-it-to-a-second-birthday (2026-09-24, a blog, so weaker) |
| rest_rossoblu | Rossoblu | closed. Last regular dinner was Nov 1; private events ran through year-end; a new concept is planned for the space | 2026 | https://whatnow.com/los-angeles/restaurants/downtown-la-restaurant-with-michelin-bib-gourmand-to-end-regular-dinner-service-after-nearly-a-decade/ (2026-09-07); LA Times list (2026-12-19) |
| rest_kismet | Kismet | closed. The LA Times list says it closed Sunday Dec 20 at lease end; Kismet Rotisserie continues | 2026 | LA Times list (2026-12-19). Kismet's homepage has no closure notice yet. |
| rest_yess | Yess Restaurant | closed late January 2026; the team plans to relocate (no new site named) | 2026 | LA Times list (2026-12-19); https://ma.to/venue/yess.restaurant (undated listing: "currently closed as the team prepares for their next chapter") |
| rest_uka | Uka | closed at Japan House on Dec 31, 2025; says it will reopen at a new venue, none announced | 2025 | https://rafu.com/2026/01/uka-restaurant-closes-will-reopen-in-new-venue/ (2026-01-09) |
| rest_gucci_osteria_bh | Gucci Osteria da Massimo Bottura | closed (last service Nov 22) | 2025 | https://www.dissapore.com/notizie/gucci-osteria-di-massimo-bottura-a-beverly-hills-chiude-improvvisamente/ (2025-11-26) |
| rest_shibumi | Shibumi | closed (July 19) | 2025 | https://whatnow.com/los-angeles/restaurants/michelin-starred-japanese-restaurant-in-downtown-l-a-announces-july-closure/ (July 2025). Its domain shibumidtla.com now returns 404. |
| rest_morihiro | Morihiro | moved from Atwater Village (3133 Glendale Blvd) to Victor Heights in fall 2025. The new street address isn't in the article; a Toast page lists "MORIHIRO Sunset, 1115 Sunset Blvd", which is unconfirmed | 2025 | https://blog.resy.com/2026/07/morihiro/ (2026-07-28) |

Gucci, Shibumi, Uka and Morihiro changed before March 2026, but the DB still lists all four as open at their old status, so they are included.

## (B) Chef moves

| chef db_id | change | source URL (date) |
|---|---|---|
| chef_mei_lin | **left 88 Club and Daybird** (announced on Instagram, reportedly April 8, 2026). Daybird is still operating without her. No new project has been named. | https://www.foodnetwork.com/profiles/talent/mei-lin/bio (undated bio quoting the post); the April 2026 date comes from Yahoo and HospitalityCareerProfile coverage surfaced in search (no direct URL captured) |
| chef_michael_cimarusti / chef_sam_baxter | Connie & Ted's closed on 2026-07-01. Cimarusti keeps Providence (still 3 stars). Baxter's next kitchen was not found. | see row A1 |
| chef_steve_samson | Rossoblu ended regular service on 2026-11-01. A new concept is planned for 1124 San Julian St; no details yet. | see row A3 |
| chef_sara_kramer / chef_sarah_hymanson | Kismet closed on 2026-12-20. They continue Kismet Rotisserie, which is not in the DB. | LA Times list (2026-12-19) |
| chef_charles_namba | Camélia is closing; see C1. Tsubaki and OTOTO continue. | see C1 |
| chef_junya_yamasaki | Yess closed January 2026 and is relocating; no new address yet. | see row A5 |
| chef_enrique_olvera | **opened San Damián**, a mariscos-focused sibling of Damian, at 1025 Abbot Kinney Blvd, Venice (the former Atla space). It opened in June 2026, and a Casamata taqueria is planned for the back. | https://blog.resy.com/2026/06/san-damian/ (June 2026); https://www.timeout.com/los-angeles/restaurants/san-damian |
| chef_william_joo | **opened Pizzeria Sei Palms** at 10700 Tabor St, LA 90034, on 2026-06-24. One source says the Pico-Robertson original (8781 W Pico) now operates as "Sei Pizza Bar" (takeout, catering, events); whatnow describes Palms as a second location. | https://whatnow.com/los-angeles/restaurants/las-beloved-tokyo-style-pizzeria-opens-its-second-location-in-palms/ (2026-06-22) |
| chef_curtis_stone | **announced Ossedia** at The Resort at Pelican Hill, Newport Beach, slated for fall 2027; Gwen exec chef Marcell Hatten will be chef de cuisine. Gwen stays at 6600 Sunset; the Westside move planned in 2025 has not happened. | https://www.bingchef.com/107857/curtis-stone-to-open-new-restaurant-in-newport-beach-orange-county-register/ (2026-12-17, syndicating the OC Register) |
| chef_mattia_agazzi | Gucci Osteria BH closed in Nov 2025. A LAmag headline says he will lead the Beverly Hills Hotel's new supper club; I did not read the article, so no name or date. | https://lamag.com/food/gucci-osterias-chef-mattia-agazzi-will-helm-the-beverly-hills-hotels-new-supper-club/ (undated in results) |
| chef_david_schlosser | Shibumi closed in July 2025; he has said only that new Japanese projects are coming. | see row A8 |

## (C) Ambiguous items (do not mark closed)

| db_id | name | issue | source URL (date) |
|---|---|---|---|
| rest_camelia | Camélia | Closing was announced on 2026-12-21, with the final dinner set for **2027-01-10**. Mark it closed in January 2027. | https://lamag.com/food/camelia-set-to-hold-its-final-dinner-service-in-january/ (2026-12-21) |
| rest_fat_flour | Fat + Flour | The Grand Central Market stall closed in May 2026, and the Culver City shop remains. The DB row doesn't say which location it means. | LA Times list (2026-12-19) |
| rest_pizzeria_sei | Pizzeria Sei | The original is either still Pizzeria Sei or now "Sei Pizza Bar". Consider adding the Palms location as a row. | see B |
| rest_pastabar | Pasta\|Bar | pastabarla.com now redirects to a spam/ad domain, which suggests the domain lapsed. Michelin still lists it at 1 star (Encino). It is probably open, but its web presence has changed. | curl check 2026-12-26 |
| rest_antico_nuovo | Antico Nuovo | anticonuovo.com redirects to a HugeDomains for-sale page. I found no closure report, and Michelin still has a page for it. | curl check 2026-12-26 |
| rest_melisse | Mélisse | Wikipedia's Michelin table shows a "temporarily closed" marker near Mélisse. Michelin's live list has it at 2 stars, and citrinandmelisse.com is live with no notice. I treat it as open. | https://en.wikipedia.org/wiki/List_of_Michelin-starred_restaurants_in_California |
| rest_bazaar | The Bazaar by José Andrés (BH) | The Beverly Hills page on thebazaar.com returns 404. This needs a check; it is not evidence of a closure. | curl check 2026-12-26 |
| rest_baroo | Baroo | The team closed its Shiku stall (Grand Central Market, not in the DB) on 2026-09-30 to focus on Baroo, so Baroo itself appears open. baroola.com did not resolve. | LA Times list (2026-12-19) |
| rest_majordomo | Majordomo | It still appears on momofuku.com at 1725 Naud St with New Year's Eve reservations, so it is open. James Bailey's chef role there was not verified. | momofuku.com (fetched 2026-12-26) |

## (D) Michelin star corrections (bonus; affects the `michelin_stars` column)

Compared against Michelin's live California starred list (2026 guide, announced in June 2026; fetched 2026-12-26). The Kato, Seline and Lielle changes are confirmed in https://yovenice.com/2026/06/25/michelin-guide-2026-kato-elevated-to-two-stars-as-seline-and-four-more-l-a-restaurants-earn-first-star/ (2026-06-25).

- **Upgrades:** Kato 1→**2**, Seline None→**1**, Lielle None→**1**.
- **n/naka:** DB has 2, but Michelin lists **1**.
- **Not on Michelin's 2026 starred list** although the DB gives them stars: n/soto, Pasjoli, Bavel, Hatchet Hall, Morihiro, Gwen, Camphor (its Michelin page shows no distinction), CUT, République, Felix, Le Comptoir, Shunji, Sushi Zo, Sushi Zo Downtown, Sushi Ginza Onodera, Knife Pleat, Spago (DB 2), Uka (closed), Gucci Osteria (closed). Some of these losses predate 2026; a search-result summary of a Robb Report article named Camphor, Gwen, Knife Pleat, Morihiro, Shibumi, Uka and 715 as losing stars in 2026 (article not readable).
- **Unchanged and confirmed:** Providence 3, Somni 3, Mélisse 2, Hayato 2, Vespertine 2, Restaurant Ki, Holbox, Kali, Osteria Mozza, Meteora, Nozawa Bar, Mori Nozomi, Citrin, Pasta\|Bar, Sushi Inaba, Shin Sushi, Sushi Kaneyoshi, Orsa & Winston and Heritage at 1 each.
- New LA one-stars that aren't in the DB: Corridor 109, KOJIMA, Miura.

## Checked, no change found
These homepages were live on 2026-12-26 with current hours and no closure notice: Providence, Somni, Kato, Vespertine, Meteora, Destroyer, Restaurant Ki (now branded under Kaneyoshi Restaurants, chef Ki Kim), Bestia, Bavel, Saffy's, Osteria Mozza, Hatchet Hall, Holbox, Gwen, Mori Nozomi, République, Felix, Mother Wolf, Citrin/Mélisse, Kali, Le Comptoir, Orsa & Winston, Camphor, Nozawa Bar, Shunji, Sushi Zo, Knife Pleat, Pasjoli, Daybird, OTOTO, Rustic Canyon, Birdie G's, Jon & Vinny's, Alta Adams, Gjelina, CUT, Sqirl, Pijja Palace, Anajak Thai, Kuya Lord, Damian, Majordomo.
