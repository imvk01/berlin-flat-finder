# Site notes

Search URLs and quirks learned in real searches. Sites change. If something stops working, fall back to the site's own filter UI.

## ImmoScout24 (immobilienscout24.de)

- Search URL (Berlin, flats, size range, max total rent, newest first):
  `https://www.immobilienscout24.de/Suche/de/berlin/berlin/wohnung-mieten?livingspace=20.0-45.0&price=-1050.0&pricetype=calculatedtotalrent&sorting=2`
  Add `&pagenumber=2`, `3`, ... for more pages.
- The result count is inflated with "almost matching" and student/WG offers. Read each card.
- From a logged-in tab you can `fetch('/expose/<id>')` and read fields from the HTML:
  `.is24qa-gesamtmiete` (warm rent), `.is24qa-wohnflaeche-ca`, `.is24qa-bezugsfrei-ab`, `.is24qa-kaution-o-genossenschaftsanteile`, `.is24qa-nebenkosten`, `.is24qa-heizkosten`. Search the body text for `Mindestmietdauer`, `befristet`, `nur für Studenten`, `WBS`, `1 Person`.
- Contact form: click the "Nachricht" button on the exposé. There are several form variants:
  - `salutation` (MALE/FEMALE/DIVERS), `lastName`, `phoneNumber`, address fields
  - either `numberOfAdults`/`numberOfKids`/`hasPets`/`incomeAmount` (free number, optional)
  - or `numberOfPersons` (ONE_PERSON/TWO_PERSON/...), `employmentRelationship` (STUDENT, WORKER, ...), `income` (OVER_2000_UPTO_3000 etc.), `moveInDateType`
  - Set React-controlled fields with the native value setter plus `input`/`change` events, then verify by reading values back.
  - **Pressing Return inside the form submits it.** Use Tab or set values by script.
  - Untick "Follow providers" (`followAnAgent`) and moving offers unless the user wants them.
  - **Click Submit with a real mouse click** (find the button, scroll to it, click). Script clicks were silently dropped for several listings.
- Verify every send in `https://www.immobilienscout24.de/messenger/conversations`. Each enquiry should appear as a conversation (labelled with agent name and address). Do not trust the "Contacted" label on the exposé page: it showed on listings never contacted.
- The built-in/headless browser often gets a CAPTCHA here. Use the user's Chrome.
- Big commercial landlords seen: ROMI Immobilien (furnished, 12-month minimum, deposit 3× net cold), berlinovo (inclusive rent), Staytoo/Neon Wood (students only), Urban Living (1 person only).

## Wunderflats (wunderflats.com)

- Search: `https://wunderflats.com/en/furnished-apartments/berlin?from=2027-01-01&to=2027-12-31&maxPrice=1050` (dates make it show only flats free for the whole period). Results include Potsdam/Brandenburg. Check the address.
- Listing HTML contains `availableFrom`, `availableTo`, `minBookingDuration`, `maxBookingDuration` (months), `deposit` (in cents). The page shows "Available from dd.mm.yyyy", "Maximum stay N months" and the cost overview (monthly rent incl. what, deposit, final cleaning fee, one-time €299 service fee).
- Booking flow `/en/book/<id>/step/...`: tenants, relocation (reason for stay, job, explanation text, "would you extend?"), review, **Request**. The explanation text is saved and reused. Rewrite it for each request.
- "WhatsApp updates" may switch to Yes. The user can turn it off in account settings.
- After a landlord accepts: email "Confirm your booking with Wunderflats!", status "Confirm your interest" in `https://wunderflats.com/en/my/bookings` with **Confirm** / **Withdraw** buttons and "N more people are also requesting". Confirming = paying first month + fee via Stripe. **User only.**
- There is no direct message to the landlord. Questions go in the request text or via Wunderflats support.

## WG-Gesucht (wg-gesucht.de)

- 1-room flats, Berlin, min size, max rent, open-ended only:
  `https://www.wg-gesucht.de/1-zimmer-wohnungen-in-Berlin.8.1.1.0.html?offer_filter=1&city_id=8&noDeact=1&sMin=20&rMax=1050&categories%5B%5D=1&rent_types%5B%5D=2`
  (`rent_types[]=2` = unbefristet). Without it you mostly get short sublets.
- Listing URL: `https://www.wg-gesucht.de/<id>.html`. Message via "Nachricht senden" on the listing. Conversations at `https://www.wg-gesucht.de/nachrichten.html`. Replies also arrive by email ("Neue Nachrichten in Ihrem Postfach").
- Many listings are students-only or sublets. Read the dates line on each card.
- Chrome may auto-translate the page. The message is still sent as typed.

## Kleinanzeigen (kleinanzeigen.de)

- Search with size filter: `https://www.kleinanzeigen.de/s-wohnung-mieten/berlin/preis::1050/c203l3331+wohnung_mieten.qm_d:20,45`
- Cards: `[data-adid]`; open via `a[href*="/s-anzeige/"]`. Description in `#viewad-description-text`, address in `#viewad-locality` / `#street-address`.
- Messaging needs login ("Nachricht schreiben", message + phone, "Send"). After sending it offers to save data to a profile. Decline unless the user wants it.
- Highest scam rate. Apply the red-flag checks.

## Immowelt (immowelt.de)

- URL filters were often ignored. Use the classified-search page and the filter UI, then read cards.

## Others

- **inberlinwohnen.de**: all state-owned landlords; most need WBS.
- **HousingAnywhere / Spotahome**: often €1,100+ or student residences.
- **thehomelike.com** redirected to a different company (Spacest). Don't sign in there. homelike.com is the real site.
- **Flatmatch (flatmatch.de)**: onboarding can crash. Let the user search and paste links. Paid "Flatmatch+" for applying.
- **STACEY**: co-living (shared), not a private flat.
