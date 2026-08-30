[rwanda-service-finder-prompt.md](https://github.com/user-attachments/files/31615295/rwanda-service-finder-prompt.md)
# RWANDA-SERVICE-FINDERBuild a complete, mobile-friendly static website called **"RWANDA SERVICE FINDER"** — a nationwide directory that helps people across Rwanda find local workers and service providers (electricians, plumbers, carpenters, masons, tailors, mechanics, tutors, cleaners, drivers, hairdressers, phone/IT repair technicians, photographers, event planners, etc.), organized by Rwanda's real provinces, districts, and sectors. Every listing should show a real phone number, real email, a real map location, and a real photo.

The site will be hosted on **GitHub Pages**, so build it as a static site: plain HTML, CSS, and vanilla JavaScript — no server-side code.

## 1. Branding & visual design
- Name: **RWANDA SERVICE FINDER**
- Feel: modern, clean, trustworthy — a professional local-services app, not a copy of the national flag.
- Use Rwanda's real flag colors only as small accents — never as big block stripes:
  - Sky blue `#00A1DE`
  - Flag yellow `#FAD201`
  - Sun gold (tiny highlights/icons only) `#E5BE01`
  - Green `#20603D`
  - Keep the base mostly white / very light gray with dark charcoal text (`#1A1A1A`); let the flag colors show up only in the logo mark, a thin header underline, buttons/links, category icons, and a thin footer trim.
- Logo idea: a simplified 6–8 ray "sunburst" mark (a nod to the flag's 24-ray sun, not a copy of it) next to the wordmark.
- One clean sans-serif font (Inter, Poppins, or system fonts). Fully responsive — most visitors will be on phones.

## 2. Languages: Kinyarwanda / English / Français
Add a language dropdown in the header (default: **Kinyarwanda**). Store every UI label in a translations object so switching is instant, no reload. Starter table — expand it as you add more text:

| Key | Kinyarwanda | English | Français |
|---|---|---|---|
| home | Ahabanza | Home | Accueil |
| search | Shakisha | Search | Rechercher |
| search_placeholder | Shaka umukozi cyangwa serivisi... | Find a worker or service... | Trouver un prestataire ou un service... |
| services | Serivisi | Services | Services |
| workers | Abakozi | Workers | Prestataires |
| register_worker | Iyandikishe nk'umukozi | Register as a worker | S'inscrire comme prestataire |
| province | Intara | Province | Province |
| district | Akarere | District | District |
| sector | Umurenge | Sector | Secteur |
| phone | Numero ya telefoni | Phone number | Numéro de téléphone |
| email | Imeyili | Email | E-mail |
| category | Ubwoko bw'akazi | Category | Catégorie |
| contact_us | Twandikire | Contact us | Contact |
| about_us | Abo turibo | About us | À propos |
| how_it_works | Uko bikorwa | How it works | Comment ça marche |
| view_on_map | Reba kuri ikarita | View on map | Voir sur la carte |
| call_now | Hamagara ubu | Call now | Appeler maintenant |
| send_email | Ohereza imeyili | Send email | Envoyer un e-mail |
| verified | Byemejwe | Verified | Vérifié |
| choose_language | Hitamo ururimi | Choose language | Choisir la langue |
| tagline | Shaka abakozi na serivisi zikenewe hafi yawe | Find workers and services near you | Trouvez des prestataires et services près de chez vous |

## 3. Pages
1. **Home** — hero + tagline + big search bar (by category or location) + featured category grid
2. **Browse by location** — cascading dropdowns Province → District → Sector, then matching listings
3. **Browse by category** — grid of service types with icons
4. **Listing detail** — name, category, description, verified badge, real photo, `tel:` link, WhatsApp link (`https://wa.me/25078XXXXXXX`), `mailto:` link, and an embedded map on their real coordinates
5. **Register as a worker** — the form described in Section 6
6. **About / How it works / Contact**

## 4. Starter categories
Ubwubatsi (Construction/Mason), Kubaza ibiti (Carpenter), Umukanishi (Mechanic), Ushinzwe amashanyarazi (Electrician), Umudozi (Tailor), Umusatuzi (Hairdresser/Salon), Umushoferi (Driver), Gusukura (Cleaning), Kwigisha (Tutoring), Guhindura telefoni/IT (Phone/IT repair), Ifoto (Photography), Guteganya ibirori (Event planning), Gusana inzu (Home repair). Give each an icon.

## 5. Real Rwanda location data
This is the current official structure — 5 provinces, 30 districts, 416 sectors. Use it exactly:

```json
{
  "Kigali City": ["Gasabo", "Kicukiro", "Nyarugenge"],
  "Northern Province": ["Burera", "Gakenke", "Gicumbi", "Musanze", "Rulindo"],
  "Southern Province": ["Gisagara", "Huye", "Kamonyi", "Muhanga", "Nyamagabe", "Nyanza", "Nyaruguru", "Ruhango"],
  "Eastern Province": ["Bugesera", "Gatsibo", "Kayonza", "Kirehe", "Ngoma", "Nyagatare", "Rwamagana"],
  "Western Province": ["Karongi", "Ngororero", "Nyabihu", "Nyamasheke", "Rubavu", "Rusizi", "Rutsiro"]
}
```

Don't hand-type all 416 sectors. Create a separate `sectors.json` (same district → array shape), start with 2–3 real sectors per district so the dropdown works right away, then fill in the rest gradually from Rwanda's National Institute of Statistics (NISR) or the "Sectors of Rwanda" list on Wikipedia/HDX.

## 6. Where the worker data comes from — read this before building
Never invent or pre-fill fake worker names, phone numbers, or emails anywhere on the site. Fabricated contact details would mislead real visitors and could accidentally match a real stranger's actual number. Instead, launch with an empty or tiny owner-verified directory, and grow it from real people registering themselves:

1. Build a **"Register as a worker"** form: full name/business name, category, province/district/sector, a short location description, real phone, real email, a short bio, and a **real photo they upload themselves** (never stock).
2. GitHub Pages has no server or database, so wire the form to one of these free options:
   - **Simplest**: a **Google Form** → linked **Google Sheet**, published as CSV/JSON (Publish to web, or a free wrapper like `opensheet.elliotekj.com`), fetched by the site's JavaScript.
   - **More scalable later**: Firebase Firestore (free tier) with a small admin login.
3. Every listing gets a `verified` field, starting `false`. New submissions sit in a moderation queue; you (the site owner) check each one is real before flipping it to verified and letting it show publicly.

Example listing schema:
```json
{
  "id": "sf-0001",
  "name": "[full name of the worker/business]",
  "category": "Ushinzwe amashanyarazi (Electrician)",
  "province": "Kigali City",
  "district": "Kicukiro",
  "sector": "Niboye",
  "address_note": "[short landmark description]",
  "lat": -1.9659,
  "lng": 30.1044,
  "phone": "+250 78X XXX XXX",
  "whatsapp": true,
  "email": "[worker's real email]",
  "photo_url": "/uploads/[photo-file].jpg",
  "bio_rw": "",
  "bio_en": "",
  "bio_fr": "",
  "verified": false
}
```

## 7. Google Maps on each listing
- **Official free method**: Google's Maps Embed API — free, unlimited use, but needs a free Google Cloud project + API key, and Google requires a billing account (card on file) to issue the key, even though normal small-site traffic is never actually charged:
  ```html
  <iframe src="https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=LATITUDE,LONGITUDE" width="100%" height="300" style="border:0" loading="lazy"></iframe>
  ```
- **Zero-setup fallback** (fine for testing, unofficial, not guaranteed forever):
  ```html
  <iframe src="https://www.google.com/maps?q=LATITUDE,LONGITUDE&output=embed" width="100%" height="300" style="border:0" loading="lazy"></iframe>
  ```

## 8. Real photos
The most reliable "real photo" for a small Rwandan business is the one the worker uploads at registration — Google often has no photo at all for small or informal businesses, especially outside Kigali. Use that uploaded photo on the listing card. Optionally add a real header banner photo per province/district page (e.g. Musanze's volcanoes, Lake Kivu at Rubavu, Nyungwe forest, Kigali's skyline) from a free source like Unsplash or Wikimedia Commons — keep these clearly separate from each worker's own real photo, never as a stand-in for it.

## 9. Tech stack & file structure
Plain HTML + CSS + vanilla JavaScript, no build step:
```
/index.html
/style.css
/script.js
/data/districts.json
/data/sectors.json
/data/translations.json
/pages/register.html
/pages/listing.html
/pages/about.html
```

## 10. Nice-to-haves if there's time
- Search-as-you-type filtering
- "Share on WhatsApp" button per listing
- Simple moderated star rating from past customers
- SEO meta tags + Open Graph tags for link previews
