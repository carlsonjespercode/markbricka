# CLAUDE.md – Riktlinjer för webbutveckling
## Kund: Oljibe Stålbyggnad AB

## Projekttyp
Företagssidor och landningssidor i **vanilla HTML, CSS och JavaScript**.
Inga ramverk, inga byggverktyg – ren webbstandard.

---

## Varumärkesidentitet – Oljibe Stålbyggnad AB

### Färgpalett

Använd alltid dessa exakta hex-värden. Konvertera från RGB-värdena i den grafiska manualen.

| Roll            | Namn                  | HEX       | RGB              | PMS                 |
|-----------------|-----------------------|-----------|------------------|---------------------|
| **Primärfärg**  | Oljibe Gul            | `#FDC224` | 253, 194, 36     | Pantone 123 C       |
| Stödfärg        | Mörkgul / Guld        | `#E9B521` | 233, 181, 33     | Pantone 7409 C      |
| Stödfärg        | Ljusgrå               | `#E3E3E3` | 227, 227, 227    | Pantone Cool Gray 2 C |
| Stödfärg        | Mellangrå             | `#BDBCBC` | 189, 188, 188    | Pantone Cool Gray 5 C |
| Stödfärg        | Mörkgrå               | `#706F6F` | 112, 111, 111    | Pantone Cool Gray 9 C |
| Text (mörk)     | Nästan svart          | `#1A1A1A` | —                | —                   |
| Bakgrund (ljus) | Vit                   | `#FFFFFF` | —                | —                   |

**CSS custom properties att alltid definiera:**
```css
:root {
  --color-primary:    #FDC224; /* Oljibe Gul – Pantone 123 C */
  --color-primary-dk: #E9B521; /* Guld – Pantone 7409 C */
  --color-gray-light: #E3E3E3; /* Cool Gray 2 C */
  --color-gray-mid:   #BDBCBC; /* Cool Gray 5 C */
  --color-gray-dark:  #706F6F; /* Cool Gray 9 C */
  --color-text:       #1A1A1A;
  --color-bg:         #FFFFFF;
}
```

Primärfärgen `#FDC224` är accentfärgen – använd den med återhållsamhet på ett enda ställe per sida för maximal effekt.

---

### Typografi

**Rubriker – Schene (varumärkestypsnitt)**
- Används för alla rubriker och display-text
- Vanligen i versaler (uppercase)
- Snitt: Black (tyngst), Bold, Regular
- Schene är ett licensierat typsnitt – ladda det lokalt eller via @font-face, inte från Google Fonts
- Fallback: `Arial, sans-serif`

**Brödtext – Open Sans**
- Snitt som används: Light, Semibold
- Tillgänglig via Google Fonts: `family=Open+Sans:wght@300;600`
- Fallback: `Calibri, Arial, sans-serif`

**CSS font-stack:**
```css
:root {
  --font-display: 'Schene', 'Arial', sans-serif;
  --font-body:    'Open Sans', 'Calibri', 'Arial', sans-serif;
}

h1, h2, h3, h4 {
  font-family: var(--font-display);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

body, p, li, blockquote {
  font-family: var(--font-body);
  font-weight: 300; /* Open Sans Light */
}
```

---

### Logotyp – användningsregler

- **Primär logotyp** (färg): symbol ovanför text "OLJIBE / STÅLBYGGNAD" – används i första hand
- **Sekundär svart**: används på ljusa ytor när färg inte är möjlig
- **Negativ (vit)**: används på mörk bakgrund (t.ex. `#1A1A1A` eller kolsvart)
- **Frizon**: lämna alltid utrymme runt logotypen motsvarande symbolens höjd på varje sida
- **Minsta storlek**: 20 mm bredd (digitalt ≈ 76px vid 96dpi)

**Förbjudet – aldrig göra:**
- Byta typsnitt i logotypen
- Flytta symbolen i förhållande till texten
- Förändra proportionerna
- Placera logotypen på färgad bakgrund (använd vit/svart bakgrundspanel om nödvändigt)
- Rotera, skugga eller lägga filter på logotypen

---

### Symbol

Smidessymbolen (de böjda järnformerna) är ett fristående designelement som kan användas som dekoration i layouts – både i `#FDC224` och svart. Använd den sparsamt som ett grafiskt accent-element, t.ex. i sidfoten eller som avdelare.

---

## Designfilosofi

Varje sida ska ha en tydlig visuell identitet. Undvik generiska AI-designmönster:
- Varm beige bakgrund + serif + terrakotta-accent
- Svart bakgrund + syragrön accent
- Tidningslayout med tunna linjer och nollad border-radius

Arbeta istället utifrån **klientens värld** – deras bransch, material, ton och publik.

### Designprocess (alltid i två steg)
1. **Planera först** – beskriv palett (4–6 hex-värden), typografi (display + brödtext), layout och signaturen (det enda element sidan kommer ihåg för).
2. **Granska planen** – är något val generiskt? Ändra det. Bygg sedan exakt enligt den reviderade planen.

---

## Tekniska krav

### HTML
- Semantisk markup: `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`
- En `<h1>` per sida, logisk rubrikhierarki (h1 → h2 → h3)
- `alt`-text på alla bilder
- `lang="sv"` på `<html>` för svenska sidor

### CSS
- CSS custom properties (`--color-*`, `--font-*`, `--space-*`) för alla återkommande värden
- Mobil-först (`min-width`-media queries)
- `prefers-reduced-motion` respekteras alltid
- Inga CSS-klasser som tar ut varandra – var noga med specificitetsordning
- Undvik `!important`

### JavaScript
- Vanilla JS, inga beroenden om det inte är absolut nödvändigt
- `defer` på script-taggar
- Progressiv förbättring – sidan ska fungera utan JS

---

## Responsivitet

Alltid tre brytpunkter som minimum:

| Breakpoint | Bredd       |
|------------|-------------|
| Mobil      | < 640px     |
| Tablet     | 640–1024px  |
| Desktop    | > 1024px    |

- Testa mentalt varje sektion på 375px (iPhone SE) och 1440px (standard desktop)
- Inga horisontella scrollbars
- Touch-mål minst 44×44px
- Fluid typografi med `clamp()` för rubriker

---

## Estetiska riktlinjer

### Typografi
- Välj alltid ett **karaktärsfullt display-typsnitt** och ett **läsbart brödtexttypsnitt** – aldrig samma familj
- Ladda från Google Fonts eller system-fonts
- Typskala: minst 5 nivåer (xs, sm, base, lg, xl/display)
- Radavstånd: 1.5–1.7 för brödtext, 1.1–1.2 för rubriker

### Färg
- Definiera alltid: primär, sekundär, accent, bakgrund, yta, text-primär, text-sekundär
- Kontrastförhållande minst 4.5:1 för brödtext (WCAG AA)
- Accentfärgen används sparsamt – ett ställe, stor effekt

### Rörelser & animationer
- Subtila, målinriktade animationer – inte dekorativa effekter överallt
- `transition: 0.2–0.3s ease` för hover-states
- Scroll-triggered reveal: `IntersectionObserver`, aldrig jQuery
- En välkoreograferad laddningssekvens slår spridda effekter

---

## Hero-sektionen

Hjälten är en tes – öppna med det mest karaktäristiska för klienten.
Alternativ att välja mellan beroende på brief:
- Fullscreen video med mörkt overlay och centrerad headline
- Storbild + ett enda kraftfullt påstående
- Interaktivt moment eller animation som demonstrerar erbjudandet
- Typografiskt statement utan bild

Undvik: stor siffra + liten etikett + gradient-accent (standardsvaret).

---

## Copywriting i designen

- Skriv från användarens perspektiv, inte systemets
- Aktiv röja som standard: "Kontakta oss" inte "Skicka förfrågan"
- Knappar beskriver exakt vad som händer: "Ladda ner guide" inte "Klicka här"
- Felmeddelanden förklarar vad som gick fel och hur man åtgärdar det
- Tomma tillstånd är en uppmaning till handling

---

## Skärmdump-workflow (visuell förfining)

När en lokal dev-server körs används Puppeteer för att ta skärmdumpar och iterativt förfina resultatet tills sidan ser korrekt ut.

### Förutsättningar
- Dev-server körs på `http://localhost:3000` (eller annan port om projektet kräver det)
- `screenshot.mjs` ligger i projektroten och används som-är

### Så här tar du skärmdumpar
```bash
# Grundläggande skärmdump
node screenshot.mjs http://localhost:3000

# Med label för att hålla koll på iterationer
node screenshot.mjs http://localhost:3000 före-fix
node screenshot.mjs http://localhost:3000 efter-fix
```

Skärmdumpar sparas automatiskt till `./temporary screenshots/screenshot-N.png` (auto-inkrementerat, skrivs aldrig över).

### Iterationsloop – följ alltid dessa steg

1. **Ta skärmdump** av aktuellt läge
2. **Läs PNG-filen** från `temporary screenshots/` – Claude ser och analyserar bilden direkt
3. **Identifiera avvikelser** med konkreta mått, t.ex:
   - "Rubriken är 32px men referensen visar ~24px"
   - "Kortavståndet är 16px men ska vara 24px"
   - "Bakgrundsfärgen är #F0F0F0 men ska vara #E3E3E3"
4. **Åtgärda** ett problem i taget
5. **Ta ny skärmdump** och jämför
6. **Upprepa** tills resultatet matchar intentionen

### Vad som alltid ska kontrolleras i varje skärmdump

- Spacing och padding mellan sektioner
- Fontstorlek, font-weight och line-height
- Exakta hex-färger (jämför mot varumärkespaletten)
- Justering och centrering
- Border-radius och skuggor
- Bildstorlekar och proportioner
- Responsivitet – ta skärmdumpar i både 375px och 1440px bredd

### Viktigt
Leverera **aldrig** en sida utan att ha tagit minst en skärmdump och verifierat resultatet visuellt. Kod som ser rätt ut i teorin kan se fel ut i webbläsaren.

---

## Leveranskrav

Varje leverans ska innehålla:
- [ ] En enda HTML-fil (eller tydlig mappstruktur om projektet är större)
- [ ] CSS i `<style>`-tagg eller separat `.css`-fil
- [ ] JS i `<script defer>`-tagg eller separat `.js`-fil
- [ ] Fungerar i Chrome, Firefox och Safari
- [ ] Inga console-errors
- [ ] Validerar i W3C Markup Validator (inga kritiska fel)

---

## Vad Claude ska undvika

- Bootstrap, Tailwind eller andra CSS-ramverk om inte uttryckligen begärt
- Generiska stockfoto-placeholders utan kontext
- Numrerade sektionsmarkörer (01 / 02 / 03) om innehållet inte faktiskt är en sekvens
- Onödig animation som gör att sidan känns AI-genererad
- Kommentarer i koden som förklarar uppenbar HTML-struktur
