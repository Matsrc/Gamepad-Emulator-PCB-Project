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

Kretsen bruker fire retningsknapper og LED-er som indikerer gyldige retningssignaler.

## Utviklingsprosessen

### 1. Digitalt kretsdesign

- Definering av innganger og utganger
- Oppsett av sannhetstabell
- Forenkling av boolske uttrykk
- Realisering med NAND-porter

Detaljert utledning av den digitale logikken kommer senere.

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

## Teknologier og fagområder

- KiCad
- PCB-design
- Boolsk algebra
- Kombinatorisk logikk
- NAND-porter
- Lodding og montering
- Testing og feilsøking

---

Utviklet som en del av ingeniørstudiet ved OsloMet.
