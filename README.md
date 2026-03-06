# Brasserie Saint Georges – Website

Officiële website voor **Brasserie Saint Georges**, Rijselstraat, Menen.

## 📁 Projectstructuur

```
saint-georges/
├── index.html          # Hoofdpagina
├── css/
│   └── style.css       # Alle stijlen
├── js/
│   └── main.js         # JavaScript (menu, form, animaties)
├── images/             # Voeg hier afbeeldingen toe
└── README.md           # Dit bestand
```

## 🚀 Lokaal starten

Geen buildstap nodig. Open gewoon `index.html` in je browser, of gebruik een lokale server:

```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve .
```

## 🌐 Deployen via GitHub Pages

1. Push de bestanden naar een GitHub repository.
2. Ga naar **Settings → Pages**.
3. Kies als source: `main` branch, map `/` (root).
4. De site is beschikbaar op `https://<gebruikersnaam>.github.io/<repo-naam>/`.

## ✏️ Aanpassingen

### Telefoonnummer & e-mail
In `index.html`, zoek naar:
```html
<a href="tel:+3256000000">+32 (0)56 00 00 00</a>
<a href="mailto:info@brasseriesaintgeorges.be">
```
Vervang door de echte gegevens.

### Google Maps
Vervang de `src` van de `<iframe>` in `index.html` door de correcte embed-link van Google Maps:
- Ga naar [maps.google.com](https://maps.google.com)
- Zoek "Rijselstraat Menen"
- Klik op **Delen → Een kaart insluiten** → kopieer de iframe-code

### Menu prijzen
Alle menugerechten en prijzen staan rechtstreeks in `index.html` onder de secties `#tab-midi`, `#tab-avond` en `#tab-drank`. Eenvoudig aanpasbaar.

### Afbeeldingen
Voeg foto's toe in de map `images/` en refereer er naar in de CSS:
```css
.over-image-inner {
  background-image: url('../images/brasserie-interieur.jpg');
  background-size: cover;
}
```

### Openingsuren
In `index.html`, zoek de tabel onder `.openingsuren` en pas de tijden aan.

## 🎨 Kleurenschema

| Variabele       | Kleur              |
|-----------------|--------------------|
| `--gold`        | `#C9A84C` – goud   |
| `--green`       | `#1a2e1e` – donkergroen |
| `--cream`       | `#f5f0e8` – crème  |

Alle kleuren zijn aanpasbaar via CSS custom properties bovenaan `style.css`.

## 📬 Reservatieformulier

Het formulier stuurt momenteel geen e-mails (puur frontend). Om echte reservaties te ontvangen, koppel je het aan:
- [Formspree](https://formspree.io) – gratis, geen server nodig
- [Netlify Forms](https://www.netlify.com/products/forms/) – bij hosting op Netlify
- Of een eigen PHP/backend endpoint

### Formspree integreren:
```html
<form action="https://formspree.io/f/JOUW_FORM_ID" method="POST">
```
Verwijder dan de `id="res-form"` JavaScript-afhandeling in `main.js`.

## 📱 Responsief

De website is volledig responsive:
- Desktop: volledige layout
- Tablet (< 900px): gestapelde kolommen
- Mobiel (< 680px): hamburger menu, enkelvoudige kolom

---

© 2026 Brasserie Saint Georges · Menen
