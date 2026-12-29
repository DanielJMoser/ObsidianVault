---
typ: übersicht
stand: 2026-12-29
---
# Beziehungsnetz

Wer zu wem gehört, wer wem Geld schuldet und wer was ausplaudert. Ein Klick auf einen Namen öffnet das Dossier.

- **Durchgezogene Linie:** offiziell
- **Gepunktete Linie:** heimlich oder nur einseitig
- **Dicker Pfeil:** Geld

## 1. Der Council of Parents®

```mermaid
flowchart TB
  subgraph PL["hält offiziell zu Susanne"]
    SP["Susanne Pichler"]
    LK["Luggi Kirchler"]
    BA["Barbara Aigner"]
    TE["Thomas Eder"]
  end
  subgraph GL["hält offiziell zum Gruber"]
    TG["Timotheus von Gruber"]
    FL["Ferdinand Lichtenau"]
    KB["Katharina Brunner"]
  end
  SP -->|hat ihn geholt| LK
  SP -->|hat sie geholt| BA
  SP -->|hat ihn geholt| TE
  TG -->|hat ihn geholt| FL
  TG -->|hat sie geholt| KB
  LK -. wählt heimlich .-> TG
  TE -. wählt heimlich .-> TG
  KB -. wählt heimlich .-> SP
  class SP,LK,BA,TE,TG,FL,KB internal-link;
```

Nach außen steht es 4:3 für Susanne, in Wahrheit 4:3 für den Gruber.

## 2. Die Familien ohne Sitz

```mermaid
flowchart LR
  SP["Susanne Pichler"]
  TG["Timotheus von Gruber"]
  AG["Amelie von Gruber"]
  AS["Angela Schrute"]
  DS["Dwight Schrute"]
  MP["Manni Plattner"]
  EH["Evelyn Haidacher"]
  HH["Hannes Haidacher"]
  SK["Sepp Kirchmair"]
  MO["Monika Pixner"]
  SP -. verspricht den Sitz .-> AS
  SP -. verspricht denselben Sitz .-> EH
  TG -. verspricht einen Sitz und lügt .-> MP
  AS --- DS
  EH --- HH
  SK -->|wartet auf sein Geld| TG
  MO -->|arbeitet für ihn| TG
  MO -->|hält zu ihr| AG
  class SP,TG,AG,AS,DS,MP,EH,HH,SK,MO internal-link;
```

## 3. Paare und Affären

```mermaid
flowchart LR
  SP["Susanne Pichler"] ---|verheiratet| FP["Fabian Pichler"]
  TG["Timotheus von Gruber"] ---|verheiratet| AG["Amelie von Gruber"]
  LK["Luggi Kirchler"] ---|verheiratet| MK["Markus Kirchler"]
  TE["Thomas Eder"] ---|verheiratet| BE["Birgit Eder"]
  AS["Angela Schrute"] ---|verheiratet| DS["Dwight Schrute"]
  EH["Evelyn Haidacher"] ---|verheiratet| HH["Hannes Haidacher"]
  LO["Lo"] ---|zusammen| DA["Daniel"]
  TG -. Affäre .- LK
  TE -. Kaffee am Samstag .- KB["Katharina Brunner"]
  AG -. weiß alles .-> LK
  BE -. verdächtigt sie .-> KB
  class SP,FP,TG,AG,LK,MK,TE,BE,AS,DS,EH,HH,KB,LO,DA internal-link;
```

Drei Ehen können im Spiel auseinandergehen: die Pichlers, die Kirchlers und die Eders. Das hängt davon ab, was Lo wem erzählt.

## 4. Geld

```mermaid
flowchart LR
  WP["Walter Pichler"] ==>|zahlt die Wohnungen| SP["Susanne Pichler"]
  NH["Notburga Hofer"] ==>|zahlte 2003 Miete| WP
  EH["Evelyn Haidacher"] ==>|Schmiergeld| SP
  HH["Hannes Haidacher"] ==>|Klettergerüst| V["Elternverein"]
  AS["Angela Schrute"] ==>|spendet der Stiftung| SP
  V ==>|8.000 € für nichts, 2024| TG["Timotheus von Gruber"]
  KB["Katharina Brunner"] ==>|zu viel Miete| TG
  TG -. schuldet die Heizung .-> SK["Sepp Kirchmair"]
  TG -. schuldet zwei Monatslöhne .-> TE["Thomas Eder"]
  SP ==>|„Taschengeld“| LO["Lo"]
  TG ==>|„Anerkennung“| LO
  class SP,NH,EH,HH,AS,TG,SK,TE,KB,LO internal-link;
```

## 5. Wer sich sonst noch kennt

```mermaid
flowchart LR
  SP["Susanne Pichler"] ---|wohnten zusammen| NH["Notburga Hofer"]
  FP["Fabian Pichler"] ---|holt Schlaftabletten| BA["Barbara Aigner"]
  SK["Sepp Kirchmair"] ---|legte ihre Leitungen| SP
  LO["Lo"] ---|Nachfolgerin| MK["Maria Kofler"]
  BA -. gibt ihr die Schuld .-> MK
  class SP,NH,FP,BA,SK,LO,MK internal-link;
```

Nur in den Dossiers, nicht im Spiel: Markus kennt den Kirchmair von der Bergrettung, Frau Hofer kennt Maria von früheren Kontrollen, und Elisabeth Lichtenau hat von Frau Aigner eine Dankeskarte bekommen.

## 6. Die Kinder

Eine Linie ist eine Freundschaft. Ein gepunkteter Pfeil heißt, dass nur einer den anderen mag.

```mermaid
flowchart LR
  Mira --- Leni
  Mira --- Nici
  Jonas --- Leni
  Jonas --- Jassi
  Jassi --- Nici
  Matteo --- Nici
  Matteo ---|Koch im Restaurant| Jassi
  Hannah --- Jassi
  Hannah --- Valentina
  Felix --- Valentina
  Felix --- Max
  Felix --- Jonas
  Leopold ---|erklärt ihr alles| Jassi
  Leopold --- Lisa
  Lisa --- Leni
  Jonas -.-> Mira
  Valentina -.-> Jonas
  Max -.-> Jonas
  Felix -.-> Nici
  Hannah -. zerstritten .- Nici
  class Mira,Leni,Nici,Jonas,Jassi,Felix,Valentina,Hannah,Matteo,Lisa,Max,Leopold internal-link;
```

- **Jassi** hat die meisten Freunde, nämlich fünf. **Max** hat nur Felix.
- **Leopold** weiß nicht, dass Jassi und Lisa ihn mögen.
- **Leni und Nici** wohnen übereinander und sind keine Freundinnen, weil Lenis Mama es nicht will.
- **Jassi und Nici** sind befreundet, obwohl ihre Eltern gegeneinander antreten.

## 7. Wer plaudert was aus

```mermaid
flowchart LR
  Mira --> N["Die Nusstorte"]
  Jassi --> N
  Jassi --> Z["Der zwölfte Platz"]
  Max --> Z
  Jassi --> W["Das WG-Jahr"]
  Felix --> O["Onkel Timo"]
  Leopold --> O
  Matteo --> O
  Matteo --> VI["Die Villa"]
  Valentina --> VI
  Leni --> VI
  Hannah --> K["Das Loch in der Kassa"]
  Nici --> K
  Leopold --> F["Freiherr von"]
  Leopold --> R["Die Runde"]
  Jonas --> R
  Jonas --> S["Samstage"]
  Leni --> S
  Matteo --> S
  Lisa --> VS["Der versprochene Sitz"]
  Max --> VS
  class Mira,Jassi,Max,Felix,Matteo,Nici,Leni,Valentina,Hannah,Leopold,Jonas,Lisa,N,Z,O,VI,K,F,R,S,W,VS internal-link;
```

## 8. Was die Erwachsenen übereinander wissen

| Wer | weiß | über |
|---|---|---|
| [[Fabian Pichler]] | wer die Nusstorte gebacken hat und wem die Wohnung in Wilten gehört hat | [[Susanne Pichler]] |
| [[Notburga Hofer]] | wer die Miete gezahlt hat | Susanne |
| [[Sepp Kirchmair]] | wer die Wohnung gezahlt hat und wer die Heizung nicht zahlt | Susanne, [[Timotheus von Gruber]] |
| [[Hannes Haidacher]] | wie viel der Platz gekostet hat | Susanne |
| [[Amelie von Gruber]] | die Affäre und die Schulden | Timotheus, [[Luggi Kirchler]] |
| [[Monika Pixner]] | wer am Abend und wer am Samstag kommt | Timotheus, Luggi, [[Thomas Eder]] |
| [[Manni Plattner]] | dass das Gutachten erfunden war, mit einer Kopie der Rechnung | Timotheus |
| [[Katharina Brunner]] | dass der Exekutor da war | Timotheus |
| [[Ferdinand Lichtenau]] | dass das „von“ verboten ist | Timotheus |
| [[Birgit Eder]] | dass ihr Mann am Donnerstag nicht im Büro ist | Thomas |
| [[Barbara Aigner]] | dass Fabian Schlaftabletten nimmt, aber nicht warum | Fabian |
