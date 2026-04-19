# iMaxN Design System

> Brand reference for Claude Code and design tools. Fetch this file to get accurate colors, fonts, and style for all iMaxN content.

---

## Brand Identity

**Brand:** iMaxN  
**Person:** Max Nüßler — Feuerwehr-Abteilungsleiter, Personal Brand, Social Media Berater  
**Platforms:** Instagram (@i_maxn), TikTok, YouTube  
**Positioning:** Operative Expertise + Systemische Analyse + Persönliche Perspektive = Thought Leadership

**Brand Personality:** Urban, energetisch, jugendlich, authentisch, direkt, auf Augenhöhe

---

## Color Palette

### Primary Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `color-primary-red` | `#E3000B` | Headlines, CTAs, grafische Akzente (Carousel) |
| `color-primary-red-alt` | `#FF0000` / `#E00A0D` | Brand-Rot allgemein |
| `color-primary-black` | `#000000` | Headlines, Body-Text, grafische Elemente |
| `color-primary-white` | `#FFFFFF` | Hintergründe, Text in Kreisen |

### Accent Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `color-accent-salmon` | `#FD7575` | Weiche Akzente, Hover-States |
| `color-accent-blue-light` | `#1F98E0` | Sekundäre Hervorhebungen |
| `color-accent-blue-dark` | `#0D6194` | Tiefere Blau-Akzente |
| `color-accent-lime` | `#E0DD1F` | Energie, Kontrast-Akzente |
| `color-accent-burgundy` | `#941517` | Dunkelrot, gesättigte Variante |

### Neutral Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `color-neutral-gray-light` | `#E7E6E7` / `#CFCFCF` | Helle Trennflächen, Hintergründe |
| `color-neutral-gray-mid` | `#A2A2A2` | Sekundärtext, deaktivierte Zustände |

---

## Typography

### iMaxN Brand Fonts

| Role | Font | Weight | Size | Case | Usage |
|------|------|--------|------|------|-------|
| Title | **KOBA** | — | Large | — | Haupttitel, Logo-Texte |
| Subtitle | **Salmond** | Bold | 36pt | — | Untertitel, ergänzende Titelzeilen |
| Body/Headings | **Aloevera Display** | Bold | variabel | — | Überschriften, Fließtext |

### Instagram Carousel Fonts

| Role | Font | Weight | Size | Case | Line-Height |
|------|------|--------|------|------|-------------|
| Headline | **Bebas Neue** (oder Condensed Display Sans-Serif) | Bold/Black | 80–140px | UPPERCASE | 0.9–1.0 |
| Subtitle | **DM Sans** oder **Poppins** | Regular/Medium | 24–32px | Sentence case | 1.3–1.5 |
| Slide Counter | wie Subtitle | Bold | 20–24px | — | — |

**Slide Counter Position:** oben rechts, 40px Abstand oben, 50px Abstand rechts

---

## Logo

**Stil:** Graffiti-Style Wortmarke "iMaxN"  
**Dominantes Element:** Das "X" — übergroß, dynamisch, kraftvoll gesetzt

### Varianten

| Variante | Beschreibung | Hintergrund |
|----------|-------------|-------------|
| Hell | Weiß/Grau mit rotem Outline + Shadow | Dunkle Hintergründe |
| Dunkel | Schwarz mit rotem Outline + Shadow | Helle Hintergründe |
| Carousel | Roter Kreis mit X, @i_maxn | Slide 8 Outro |

**Instagram Handle:** `@i_maxn`

---

## Instagram Carousel System

**Canvas:** 1080 × 1350px (4:5) · Hintergrund: `#FFFFFF`  
**Vollständige Tokens:** `design-tokens.json`

### 8-Slide Struktur

| Slide | Typ | Kern-Element |
|-------|-----|-------------|
| 1 | Hook | Rote Italic-Headline + schwarzer Pfeil rechts |
| 2 | Content | Schwarze Headline + roter Subtitle + schwarze Linie links |
| 3 | Transition | Rot + Schwarz Headline + vertikale Linie + Timeline-Dot |
| 4 | Info | Subtitletext oben + diagonale rote Linie mit Dot |
| 5 | Info | Subtitletext Mitte-links + roter Dot + horizontale Linie |
| 6 | Datum-Highlight | Großer schwarzer Kreis (450px) mit weißem Text + Bögen |
| 7 | CTA | Headline links-unten + großer roter Arc + Klick-Buttons |
| 8 | Outro | iMaxN-Logo + @i_maxn + Instagram-UI-Mock |

### Graphic Elements

| Element | Farbe | Größe | Slides |
|---------|-------|-------|--------|
| Pfeil (links-zeigend) | `#000000` | Mittelgroß | 1 |
| Horizontale Linie | `#000000` / `#E3000B` | 4–6px Stroke | 2, 4, 5, 6 |
| Vertikale Linie | `#000000` | 4px Stroke | 3 |
| Timeline-Dot + Linie | `#E3000B` | Dot Ø16px, 4px Stroke | 3, 4, 5 |
| Großer Filled Circle | `#000000` | Ø450px | 6 |
| Arc/Kreisbogen | `#000000` / `#E3000B` | 20–30px Stroke | 6, 7 |
| Klick-Icon-Kreis | `#E3000B` + `#000000` Icon | — | 7 |
| Instagram-UI-Mock | `#000000`, Bookmark `#E3000B` | — | 8 |

### Design-Prinzipien

- **Whitespace:** Großzügig, Slides wirken luftig
- **Hierarchie:** Massive Headlines dominieren, Subtitles ergänzen dezent
- **Kontrast:** Wechsel zwischen extrem Bold/Condensed und leichtem Body-Text
- **Grafik-Stil:** Geometrisch, minimalistisch — nur Linien, Kreise, Bögen. Keine Fotos, keine Illustrationen
- **Progression:** Laut/aufmerksamkeitsstark (Slide 1) → Informativ/ruhig (Slides 4–5) → CTA (Slides 7–8)

---

## Voice & Tone

**Grundton:** Locker, direkt, authentisch, auf Augenhöhe  
**Ansprache:** Konsequent "Du" auf allen Plattformen

### Verbindliche Regeln

- Keine Gedankenstriche als Satztrenner (Komma verwenden)
- Emojis: 0–3 pro Post, gezielt (👉 Emphase, 🔴 Dringlichkeit)
- Absätze: 2–4 Sätze, Einzelsatz-Absätze als stilistischer Akzent (max. 2–3×)
- Rhetorischer Bruch ("Klingt nach X? Ist es nicht."): max. 2× pro Post
- Ich-Perspektive, gelegentlich "wir" (Feuerwehr/Institution)
- Fließtext als Standard, Bullet-Points nur wenn inhaltlich sinnvoll
- LinkedIn: max. 3 Hashtags, max. 3.000 Zeichen

### Hook-Typen

1. **These mit Doppelpunkt:** "Sport im Dienst: Ein Benefit, das mehr ist."
2. **Szenischer Einstieg:** "Samstag. 7:00 Uhr. Alarmierung."
3. **Provokante Gegenüberstellung:** "Der öffentliche Dienst hat viele gute Seiten. Aber eben nicht nur."

### Performance-Formel

Aktueller Anlass + szenischer Einstieg + persönliche Beteiligung + gesellschaftliche Relevanz

---

## Usage with Claude Code

```
Fetch the raw file to load the current design system:
https://raw.githubusercontent.com/iMaxN/iMaxN-design-system/main/design-system.md

For machine-readable tokens:
https://raw.githubusercontent.com/iMaxN/iMaxN-design-system/main/design-tokens.json
```

**When to load:** Before creating Carousel posts, designing visuals, writing iMaxN content, or any task where brand consistency matters.
