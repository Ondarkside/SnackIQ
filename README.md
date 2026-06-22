# 🍏 SnackIQ

**Intelligente Snack-Beratung & Tracking für österreichische und deutsche Supermärkte.**

SnackIQ ist eine mobile-first Single-Page-Web-App im **Liquid-Glass-Design** (iOS-inspiriert), die anhand von Geschmack, Kategorie, Kalorien, Protein und Ernährungsweise den passenden Snack aus 90+ realen Supermarkt-Produkten empfiehlt – inkl. Nutri-Score, Nährwerten, Preis-Range und Verfügbarkeit pro Markt.

> Eine einzelne `index.html` – kein Build-Schritt, kein Backend. Einfach öffnen oder statisch hosten.

---

## ✨ Features

- **Snack-Such-Wizard** in 5 Schritten: 12 Geschmäcker, Kategorien + Freitext, Kalorien (Presets/Slider), Protein (Presets/Spinner), Einschränkungen (vegan, glutenfrei, bio …).
- **Match-Engine** mit Score, sortiert nach Passgenauigkeit.
- **Supermarkt-Filter** auf der Ergebnisseite: zeigt z. B. bei *SPAR* nur SPAR-Produkte (BILLA, SPAR, HOFER, LIDL, PENNY, INTERSPAR, MERKUR, MPREIS, dm).
- **Produktkarten** mit genauem Namen + Hersteller, Nutri-Score-Badge, Nährwert-Pills, Preis, ausklappbaren Zutaten/Allergenen, Favoriten- & Warenkorb-Button.
- **Warenkorb** mit Gesamt-Nährwerten und animierter SVG-Gauge (gewichteter Nutri-Score), Sortierung, Speichern & Teilen.
- **„Dein Wrapped"** – Spotify-Wrapped-artige Statistiken: Snack-Typ, Lieblings-Snack, Top-Kategorie, Ø Nutri-Score, Kalorien/Protein, Top-Supermarkt.
- **KI-Berater** (Chat) – nutzt die Anthropic Claude API (optionaler API-Key), mit lokaler, regelbasierter Fallback-Beratung ohne Key.
- **Accounts & Persistenz** komplett lokal (localStorage), inkl. Avatar, Profil, Verlauf, Favoriten, Daten-Export/Import.
- **Free / Plus-Modell** (Demo): Free = max. 6 Produkte/Woche & nur Nutri-Score in den Stats; Plus = alles frei.
- **Themes & Einstellungen**: 5 iOS-Akzentfarben, „Animationen reduzieren", bevorzugte Märkte, Ernährungsziele u. v. m.

---

## 🚀 Lokal starten

Da es eine statische Datei ist, gibt es zwei Wege:

```bash
# 1) Einfach im Browser öffnen
#    index.html doppelklicken

# 2) Empfohlen: über einen lokalen Server (volle localStorage-Unterstützung)
python -m http.server 5577
# dann http://localhost:5577 öffnen
```

---

## 🌐 Deployen

Weil es nur statische Dateien sind, funktioniert jedes Static-Hosting:

| Anbieter | Schritte |
|---|---|
| **GitHub Pages** | Repo → *Settings → Pages* → Branch `main` / Root `/` auswählen → URL `https://<user>.github.io/<repo>` |
| **Netlify Drop** | Ordner auf [app.netlify.com/drop](https://app.netlify.com/drop) ziehen → sofort öffentliche URL |
| **Vercel / Cloudflare Pages** | Repo importieren oder Ordner hochladen |

**iPhone-App-Feeling:** Seite in Safari öffnen → Teilen → *Zum Home-Bildschirm*.

---

## 🔒 Daten & Privatsphäre

- Alle Daten (Konto, Warenkorb, Verlauf, Favoriten, Einstellungen, Chat) liegen ausschließlich im **`localStorage` des Browsers** – kein Server, keine Cloud.
- Pro Browser/Gerät getrennt. Übertragung via **Profil → Daten exportieren/importieren** (JSON).
- Der optionale Anthropic API-Key wird nur lokal im Browser des jeweiligen Nutzers gespeichert – **niemals im Code** und nicht im Repo.

---

## 🤖 KI-Chat (optional)

Der Snack-Coach funktioniert sofort über eine lokale Wissensbasis. Für die volle KI-Beratung:
**Profil → KI-Berater → Anthropic API-Key (`sk-ant-…`)** eintragen. Der Chat ruft dann `claude-sonnet-4-6` direkt aus dem Browser auf.

---

## 💎 Free / Plus (Demo)

Dies ist ein simuliertes Bezahlmodell zu Demozwecken (keine echte Zahlung). Plus kostet im Modell **7,99 €/Monat**. Aktivierung erfolgt im Frontend per Demo-Code, der im Quellcode hinterlegt ist (`MASTER_KEY` in `index.html`).

---

## 🛠️ Tech

- Vanilla **HTML / CSS / JavaScript**, eine Datei, keine Dependencies.
- CSS: Glasmorphismus, CSS-Variablen für Theming, SVG-Gauge.
- Persistenz: `localStorage` mit In-Memory-Fallback (Sandbox-sicher).

---

## ⚠️ Hinweis

Produkt-, Nährwert- und Preisangaben sind **Annäherungen** zu Demonstrationszwecken und können vom tatsächlichen aktuellen Sortiment abweichen. SnackIQ ist **keine medizinische oder Ernährungsberatung**.

---

## 📄 Lizenz

[MIT](LICENSE)
