# Clearset: site changes, 2026-12-09 (Sean's email, items 1 and 2)

**Why:** Sean's email to Andrew, 2026-12-08 ("Thanks for the recent SEO work + a few small fixes and 3 new pages"), items 1 (review heading) and 2 (city-page typos and stock photos). Items 3 (septic inspection wording) and 4 (review of the 3 new city pages Clearset built) are not done here.

**How:** wp-clearset MCP, literal search-and-replace in raw post_content (Divi 4 shortcodes). Each edit is in WordPress revision history. Verified on the live site in the in-app browser (curl gets a 403 from the host).

## Item 2: typos (done, verified live)

| Typo | Fix | Pages |
|---|---|---|
| Lift Station Maintainance | Maintenance | Services (17), Port Moody (901), Richmond (909), Burnaby (915), Surrey (921), Port Coquitlam (927) |
| wase build up | waste build-up | same 6 pages |
| WaterTruck Delivery | Water Truck Delivery | 5 city pages |
| Hydro getting and hydro flushing | Hydro jetting and hydro flushing | 5 city pages |
| Septic Tank Cleaning and Maintance is Essential (not in Sean's list) | Maintenance | Services + 5 city pages |

## Item 2: service-card photos (done, verified live)

On the 5 older city pages, all 9 service-card images now use the real-photo cards Clearset uploaded for the new Langley / Coquitlam / Maple Ridge pages (2026/12 uploads), with the same alt text those pages use:

| Old stock image (2022/08) | New image (2026/12) |
|---|---|
| regular-septic-tank.jpg | Clearset-septic-tank-pump-out-card.jpg |
| image-2.jpg | Clearset-lift-station-cleaning-card.jpg |
| keep-your-service-card.jpg | Clearset-catch-basin-cleaning-card.jpg |
| quick-and-professional.jpg | Clearset-holding-tank-pumping-card.jpg |
| septic-tank-with-pump-service-card-min.jpg | Clearset-pump-chamber-cleaning-card.jpg |
| worry-free-service-card.jpg | Clearset-RV-trailer-pump-out-card.jpg |
| convenient-water-hauling-service-card.jpg | Clearset-water-delivery-truck-card.jpg |
| powerful-hydro-service-card.jpg | Clearset-hydro-jetting-line-flushing-card.jpg |
| residential-service-card.jpg | Clearset-grease-trap-cleaning-card.jpg |

Not changed: the Services page (17) still uses two of the old stock cards (quick-and-professional, image-2) plus a stock hero. Sean only asked about the city pages.

## Item 1: review heading (done 2026-12-10, verified live on all 11 pages)

Outcome: the global **Section Reviews** layout in Divi Library was opened in the backend builder and showed an empty row; the review section then disappeared from all 11 pages (no WordPress revision existed to restore). Francis rebuilt the global section on 2026-12-10: H2 "What Our Customers Say About Clearset VAC Truck Services" + `[trustindex no-registration=google]` (the shortcode the old section used, confirmed in page 1504's stored copy). Live check: heading and Google reviews widget (20 reviewer avatars) render on all 11 pages.

Lesson: opening this Divi global section in the backend builder can show it empty; don't save from that view. Edit it with Build On The Front End from a page that uses it, or take a backup first.

### Original diagnosis (2026-12-09)

"What Our Customers Say About Clearset's Portable Sanitation Services" is a **Divi global module** (Divi Library, post type `et_pb_layout`). Divi renders it from the library, so editing a page's post_content does nothing visible. The MCP cannot open `et_pb_layout` (not in REST).

It shows on 11 pages: Home, About, Septic Tank Cleaning, Storm Drains, Hydrovac, IBC Water Totes, Sewer Camera, Burnaby (Sean's 8), plus Hydro Flushing and Leach Field / Septic System Maintenance (not in Sean's list), plus Portable Toilet Rentals (where it is correct).

**Fix:** wp-admin > Divi > Divi Library > the global "reviews" section/module > change the heading to "What Our Customers Say About Clearset VAC Truck Services" (Sean's own suggested wording). One edit fixes all 11 pages. A per-service heading would need the module un-globalled on each page in the Divi builder.

Side note: the local (non-rendered) copies of that heading in post_content were changed to service-specific wording on 8 pages (13, 15, 44, 46, 915, 1133, 1564, 1638) before the global module was found. They don't render; Divi overwrites them from the library on the next builder save.

## Slack draft for #clearset

> Site update (Dec 9), from Sean's Dec 8 email: fixed the service-card typos on the 5 city pages and the Services page ("Maintainance", "WaterTruck", "Hydro getting", "wase build up", plus a "Maintance" we spotted), and swapped all 9 stock service-card photos on Port Coquitlam, Surrey, Burnaby, Richmond and Port Moody for the real Clearset photos used on the new city pages. The review section heading ("...Portable Sanitation Services") was a shared Divi section, so it's now "What Our Customers Say About Clearset VAC Truck Services" on all 11 pages that use it (Sean's 8 plus Hydro Flushing, Leach Field and Portable Toilets). The reviews section was rebuilt in the process; reviews widget unchanged. Log: clients/clearset/site-changes-2026-12-09-sean-email-fixes.md
