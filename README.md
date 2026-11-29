# Gamepad Emulator – PCB-prosjekt

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB--design-287849?style=for-the-badge)
![Digital elektronikk](https://img.shields.io/badge/Digital_elektronikk-334155?style=for-the-badge)

**Semesterprosjekt ved OsloMet – høsten 2026**

<p align="center">
  <img src="bilder/05-ferdig-innkapsling.jpg" width="500">
</p>

## Om prosjektet

Prosjektet gikk ut på å utvikle en spillkontroller ved hjelp av digital elektronikk. Målet var å gå fra en logisk problemstilling til et fysisk produkt gjennom kretsdesign, PCB-design, lodding, montering og testing.

Kretsen bruker fire retningsknapper og LED-er som indikerer gyldige retningssignaler. Motstridende retninger opphever hverandre, og nedoverbevegelse blokkerer sideveis bevegelse når ned-utgangen er aktiv. Logikken er bygget med 2-inngangs NAND-porter, uten mikrokontroller i selve logikkretsen.

## Mitt bidrag til prosjektet

Vi var fire studenter i gruppen og fordelte arbeidsoppgavene mellom oss. I starten jobbet jeg sammen med en annen student med den digitale logikken. Vi laget sannhetstabellen, Karnaugh-diagrammene, de boolske uttrykkene og NAND-realiseringene.

Videre var jeg med på å ferdigstille kretsskjemaet i KiCad, finne riktige footprints og jobbe med PCB-design og routing. Jeg var også med på å lodde komponenter, montere kretskortet og teste at det fungerte som forventet.

## Utfordringer underveis

En av utfordringene vi møtte var at LED-ene flimret og ikke lyste som de skulle. Vi brukte derfor et multimeter til å undersøke spenningen og strømmen i kretsen. Vi oppdaget blant annet at seriemotstandene hadde for høy motstandsverdi, noe som begrenset strømmen gjennom LED-ene.

Vi byttet motstandene, og kretskortet fungerte til slutt som forventet.

## Hva jeg har lært

Dette var mitt første større PCB-prosjekt, og jeg hadde lite erfaring med kretskortdesign fra før. Gjennom prosjektet lærte jeg mye om digital elektronikk, KiCad og hvordan man går fra en idé til et fysisk kretskort.

Jeg lærte også hvor viktig det er å teste underveis og bruke et multimeter til å finne feil.

Hvis jeg skulle gjort prosjektet på nytt, ville jeg sett på en bedre løsning for strømforsyningen, slik at vi slipper å bruke en Arduino som ekstern strømkilde.

Det jeg er mest fornøyd med, er at vi fikk samarbeidet godt som gruppe og laget et fungerende produkt fra bunnen av.

## Utviklingsprosessen

### 1. Digitalt kretsdesign

![Systemoversikt](dokumentasjon/blokkdiagram.svg)

Vi brukte en sannhetstabell og fire Karnaugh-diagrammer for å finne de boolske funksjonene. Logikken ble realisert med 14 aktive NAND-porter fordelt på fire 74HC00-brikker.

[Se sannhetstabell, Karnaugh-diagrammer og boolske uttrykk](dokumentasjon/digital-logikk.md)

### 2. PCB-design

Kretsskjema og kretskort ble utviklet i KiCad. Designet består av et tolags kretskort.

[Se elektrisk kretsskjema (PDF)](kretsskjema.pdf)

[Se originale KiCad-filer](kicad/)

### 3. Lodding og montering

<p align="center">
  <img src="bilder/01-lodding.jpg" width="46%">
  <img src="bilder/04-montert-kretskort.jpg" width="46%">
</p>

### 4. Innkapsling

<p align="center">
  <img src="bilder/06-montering-i-kapsling.jpg" width="46%">
  <img src="bilder/05-ferdig-innkapsling.jpg" width="46%">
</p>

### 5. Testing

<p align="center">
  <img src="bilder/07-testing.jpg" width="450">
</p>

## Demonstrasjon

Videoen viser testing av det ferdig monterte kretskortet, hvor retningsknappene aktiveres og LED-ene indikerer de logiske utgangssignalene.

https://github.com/user-attachments/assets/933d48a6-9f9e-4cf6-bf88-f7e6a5685821

## Prosjektfiler

| Fil eller mappe | Innhold |
|---|---|
| [bilder/](bilder/) | Bilder og demonstrasjonsvideo |
| [kicad/](kicad/) | Originale KiCad-designfiler |
| [kretsskjema.pdf](kretsskjema.pdf) | Elektrisk kretsskjema |
| [dokumentasjon/](dokumentasjon/) | Sannhetstabell, Karnaugh-diagrammer og boolske uttrykk |

## Teknologier og fagområder

- KiCad og tolags PCB-design
- Boolsk algebra og kombinatorisk logikk
- 74HC00 NAND-porter, trykknapper og LED-er
- Lodding, montering, testing og feilsøking

---

Utviklet som et gruppeprosjekt ved OsloMet. Den digitale utledningen er en etterfølgende faglig gjennomgang, digitalisert med AI-assistanse.
