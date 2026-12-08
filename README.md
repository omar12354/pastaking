# The Pasta King – website

Statische informatiesite (geen bestellingen) met menu, ingrediënten, openingstijden, adres, reviews en socials.
Open `index.html` rechtstreeks in de browser of via `python3 -m http.server`.

## Wat zit erin
- **Hero als scroll-verhaal** – het bord schuift naar het midden, draait mee met je scroll en er verschijnen korte teksten.
- **Menucarrousel** – veeg of klik door alle borden, kies kip of garnalen en klein of groot.
- **Ingrediënten-venster** – tik op een pasta voor alle ingrediënten, prijzen en opties (zonder zoom-effecten).
- **"Zo wordt het jóúw pasta"** – onder Over ons bouwt de pasta zich één keer stap voor stap op zodra je er bent (met knop "Opnieuw afspelen").
- Volledige menukaart, extra's, Tip van de King, over ons, openingstijden (met "nu open"), kaart, reviews en socials.

## Gegevens aanpassen
Bovenaan het `<script>` in `index.html`: `INFO` (adres, tijden, telefoon, WhatsApp, Thuisbezorgd), `GOOGLE` (review-links) en `REVIEWS`.
Menu en prijzen staan in `PASTAS` en `EXTRAS`.

## Beelden
- `assets/pasta/` – de originele sfeerfoto's per gerecht.
- `assets/plates/` – dezelfde borden vrijstaand en omgerekend naar bovenaanzicht (voor het 3D-effect); `sm/` zijn kleine versies.
- `assets/ingredients/` – close-ups van de ingrediënten.

Een nieuwe foto toevoegen: zet hem in `assets/pasta/` en maak er (met dezelfde naam) een vrijstaand bovenaanzicht van in `assets/plates/`.
