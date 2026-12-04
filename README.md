# The Pasta King – website

Statische informatiesite in de huisstijl van The Pasta King (krijtbord, rode balken, Montserrat + script-accent).
Er wordt niet via de site besteld: de site toont menu, openingstijden, adres, hoe je bestelt, Google-reviews en socials.

- `index.html` – volledige site
- `assets/` – logo, originele menukaart
- `assets/pasta/` – foto's van de echte pasta's (zie `LEESMIJ.txt` daar)

## Gegevens invullen
Bovenaan het `<script>` in `index.html` staan drie blokken:
- `INFO` – adres, telefoon, WhatsApp, Thuisbezorgd-link en openingstijden per dag
- `GOOGLE` – place ID, review-link, score/aantal reviews, optioneel een Places API-sleutel voor live reviews
- `REVIEWS` – uitgelichte reviews (letterlijk overgenomen van Google)

Openen: dubbelklik `index.html`, of `python3 -m http.server` en ga naar http://localhost:8000.
