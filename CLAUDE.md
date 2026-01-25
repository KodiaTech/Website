# KodiaTech Website

## Projektübersicht

Statische Landing Page für KodiaTech Nils Prommersberger – ein Einzelunternehmen das mobile Apps entwickelt.

Die Website dient primär als Geschäftspräsenz für den Apple Developer Program (Organization) Account.

## Tech Stack

- **Pure HTML5 + CSS3** – Kein Framework, kein Build-Prozess
- **Hosting:** GitHub Pages
- **Domain:** kodia-tech.com
- **Repository:** `kodiatech/kodiatech.github.io` (GitHub Organization)

## Design Guidelines

### Farbpalette

| Farbe | Hex | Verwendung |
|-------|-----|------------|
| Bernstein/Amber | `#F59E0B` | Akzente, CTAs, Hover-States |
| Amber Light | `#FCD34D` | Hover-Variante |
| Anthrazit | `#1F2937` | Texte, dunkle Hintergründe |
| Anthrazit Dark | `#111827` | Footer, Hero-Gradient |
| Gray 50 | `#F9FAFB` | Helle Hintergründe |
| White | `#FFFFFF` | Haupt-Hintergrund |

### Typografie

- **Font:** System-Fonts (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`)
- **Überschriften:** Bold (700), `clamp()` für responsive Größen
- **Fließtext:** 18px, line-height 1.6

### Design-Prinzipien

- Modern & minimalistisch – Viel Whitespace
- Mobile-first – Responsive Design
- Keine Bilder notwendig – Fokus auf Typografie und Farbe
- Subtile Animationen – Hover-Effekte, sanfte Transitions (0.2s ease)

## Seitenstruktur

```
index.html          # Deutsche Hauptseite (One-Pager)
style.css           # Alle Styles (CSS Variables)
impressum.html      # Impressum (rechtlich erforderlich)
CNAME               # Custom Domain für GitHub Pages
en/                 # (Optional) Englische Version
  index.html
  legal.html
```

## Inhaltliche Sektionen (index.html)

1. **Hero** – "KodiaTech" + Tagline "Mobile Apps, die verbinden."
2. **Über uns** – Kurze Beschreibung der Firma
3. **Produkt** – UnionUp: "Kommunikation und Organisation für Betriebsräte"
4. **Kontakt** – E-Mail-Link
5. **Footer** – Impressum-Link, Copyright

## Produkt: UnionUp

UnionUp ist eine Cross-Platform Management-App für Vereine, Gewerkschaften und Gemeinschaftsorganisationen.

### Kernfeatures
- **Finanzverwaltung** – Wallets, Transaktionen, Buchführung
- **Inventarverwaltung** – Verbrauchsmaterialien und Bestände tracken
- **Mitgliederverwaltung** – Benutzerprofile und Informationen
- **Rollensystem** – Rollenbasierte Zugriffskontrolle mit feingranularen Berechtigungen
- **Eventmanagement** – Veranstaltungen planen und verwalten

### Technologie
- **Mobile App:** .NET MAUI (iOS & Android)
- **Web App:** Blazor WebAssembly
- **Backend:** ASP.NET Core mit Entity Framework Core
- **Datenbank:** PostgreSQL (Multi-Database-Architektur: separate DB pro Organisation)
- **Offline-Sync:** Lokale SQLite-Datenbank mit Three-Way-Sync (Server ↔ Lokal ↔ UI)

### Zielgruppe
- Vereine
- Studentenverbindungen
- Gemeinschaftsorganisationen
- Clubs

## Impressum (§ 5 TMG)

Das Impressum MUSS enthalten:
- **Firma:** KodiaTech Nils Prommersberger
- **Inhaber:** Nils Prommersberger
- **Anschrift:** [PLATZHALTER - muss vom User ergänzt werden]
- **Kontakt:** kontakt@kodia-tech.com
- **USt-IdNr:** [PLATZHALTER - falls vorhanden]

Verwende Platzhalter wie `[ADRESSE EINTRAGEN]` für fehlende Daten.

## Mehrsprachigkeit

Falls englische Version benötigt:
- Separate HTML-Dateien im `/en/` Ordner
- Sprachschalter (DE | EN) in der Navigation
- `impressum.html` → `en/legal.html`

## Deployment Checkliste

1. [ ] CNAME-Datei erstellen mit Inhalt: `kodia-tech.com`
2. [ ] GitHub Pages aktivieren (Settings → Pages → Branch: main)
3. [ ] DNS-Einträge beim Domain-Provider:
    - A-Record: `185.199.108.153` (und .109, .110, .111)
    - CNAME: `www` → `kodiatech.github.io`
4. [ ] HTTPS aktivieren in GitHub Pages Settings

## Offene TODOs

- [ ] `impressum.html` erstellen
- [ ] Adresse im Impressum eintragen (User-Input erforderlich)
- [ ] Kontakt-E-Mail verifizieren: kontakt@kodia-tech.com
- [ ] CNAME-Datei erstellen
- [ ] (Optional) Englische Version `/en/`
- [ ] (Optional) Logo einfügen wenn fertig

## Hinweise für Claude Code

- Halte den Code minimal – keine Frameworks, keine Build-Tools
- Verwende semantic HTML (`<header>`, `<main>`, `<section>`, `<footer>`)
- CSS Variables sind bereits definiert in `:root`
- Responsive Breakpoint bei 600px
- Bei Textänderungen: Kurz und prägnant, deutscher Sprachstil
- Impressum-Adresse kann nur der User ergänzen – Platzhalter verwenden