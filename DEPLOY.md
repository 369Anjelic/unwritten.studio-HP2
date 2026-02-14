# unwritten.studio auf Netlify deployen

## 2-Minuten-Lösung

### Schritt 1: Datei downloaden
Deine Website ist fertig: `index.html`

### Schritt 2: Ins Netlify-Panel
1. Geh zu: https://app.netlify.com/teams/369anjelic/sites/unwritten-studio
2. Scrolle zu **"Deploys"** Reiter
3. Klick **"Deploy new site"** oder Drag-and-Drop-Zone

### Schritt 3: Datei hochladen
- **Drag** `index.html` in die Upload-Zone
- Warte ~10 Sekunden
- **DONE.** Live unter: `https://unwritten-studio.netlify.app`

---

## Alternative: Command Line (noch schneller)

Auf deiner lokalen Machine:

```bash
# Download folder zuerst (aus dieser Output-Section)
cd ~/Downloads/unwritten-studio

# Option A - Vercel (einfach)
vercel deploy --prod --name unwritten-studio
# URL: unwritten-studio.vercel.app

# Option B - Netlify (dein Setup)
netlify deploy --prod --site 19a804aa-5b3e-421a-a7bf-e5db031faa23
# URL: unwritten-studio.netlify.app
```

---

## Was du bekommst

✅ 100% responsive Design (Desktop, Tablet, Mobile)
✅ Alle Hero-Sections, Features, Quotes, Showcases
✅ Team-Carousel mit scrollbarem Team
✅ Lab-Rooms Grid (11 Companion-Experimente)
✅ Alle Links funktionieren (externe zu euren Subdomains)
✅ Dark Footer mit Contact-Links

---

## Technisches

- **Single HTML file** – keine Build-Steps, kein Node nötig
- **Vanilla CSS + JS** – keine Dependencies
- **30KB komplett** – super schnell
- **SEO-ready** – alle Meta-Tags gesetzt

---

## Status

- **Netlify Projekt**: ✅ Erstellt (`unwritten-studio`)
- **Website Code**: ✅ Gebaut & Ready
- **Deployment**: ⏳ Warte auf dich (2 Min)

Los geht's! 🚀
