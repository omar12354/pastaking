# The Pasta King – website

Statische informatiesite (geen bestellingen) met menu, ingrediënten, openingstijden, adres, reviews en socials.
Open `index.html` rechtstreeks in de browser of via `python3 -m http.server`.

## Wat zit erin
- **Hero met inzoom-duik** – een 3D-bord dat kantelt met je muis; bij scrollen duik je recht de pasta in.
- **3D-menucarrousel** – draai/veeg door alle borden, kies kip of garnalen en klein of groot.
- **Zoomlab** – tik op een pasta: het bord vliegt naar het midden, met vergrootglas en een tour langs elk ingrediënt.
- Volledige menukaart, extra's, Tip van de King, over ons, openingstijden (met "nu open"), kaart, reviews en socials.

## Gegevens aanpassen
Bovenaan het `<script>` in `index.html`: `INFO` (adres, tijden, telefoon, WhatsApp, Thuisbezorgd), `GOOGLE` (review-links) en `REVIEWS`.
Menu en prijzen staan in `PASTAS` en `EXTRAS`.

## Beelden
- `assets/pasta/` – de originele sfeerfoto's per gerecht.
- `assets/plates/` – dezelfde borden vrijstaand en omgerekend naar bovenaanzicht (voor het 3D-effect); `sm/` zijn kleine versies.
- `assets/ingredients/` – close-ups voor het zoomlab.

Een nieuwe foto toevoegen: zet hem in `assets/pasta/` en maak er (met dezelfde naam) een vrijstaand bovenaanzicht van in `assets/plates/`.
