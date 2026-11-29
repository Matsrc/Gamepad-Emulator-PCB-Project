# Gamepad Emulator – PCB-prosjekt

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB--design-287849?style=for-the-badge)
![Digital elektronikk](https://img.shields.io/badge/Digital_elektronikk-334155?style=for-the-badge)

**Semesterprosjekt ved OsloMet – høsten 2026**

<p align="center">
  <img src="bilder/05-ferdig-innkapsling.jpg" width="500" alt="Ferdig gamepad-emulator">
</p>

## Om prosjektet

Vi laget en gamepad-emulator med fire retningsknapper og LED-er som viser hvilke bevegelser som er tillatt. Opp og ned opphever hverandre, og det samme gjør venstre og høyre. Det er heller ikke mulig å bevege seg diagonalt nedover. Vi brukte NAND-porter til å styre logikken og laget et tolags kretskort i KiCad. Selve logikken fungerer uten en mikrokontroller.

## Mitt bidrag

Vi var fire i gruppen. Jeg jobbet først med den digitale logikken sammen med en annen student. Etterpå hjalp jeg til med å lage og teste kretskortet.

- **Digital logikk:** Jeg var med på å lage sannhetstabellen, Karnaugh-diagrammene og de boolske uttrykkene. Deretter tegnet vi logikken med NAND-porter.
- **KiCad:** Jeg hjalp til med kretsskjemaet og med å finne riktige footprints til komponentene.
- **PCB-design:** Jeg var med på PCB-designet og routingen av forbindelsene mellom komponentene.
- **Produksjon og testing:** Jeg loddet flere komponenter og var med på montering og testing av kretskortet.

## Demonstrasjon

Video av det ferdige kretskortet i bruk:

https://github.com/user-attachments/assets/933d48a6-9f9e-4cf6-bf88-f7e6a5685821

## Utfordringer og hva jeg lærte

Under testing flimret LED-ene og lyste ikke ordentlig. Vi brukte et multimeter til å måle spenning og strøm. Vi fant blant annet ut at seriemotstandene hadde for høy verdi, slik at det gikk for lite strøm gjennom LED-ene. Etter at vi byttet motstandene, fungerte kretskortet som forventet.

Dette var mitt første større PCB-prosjekt. Jeg lærte hvordan man går fra en idé til et ferdig kretskort, og hvor viktig det er å teste underveis. Hvis jeg skulle gjort prosjektet på nytt, ville jeg valgt en enklere måte å forsyne kretskortet med 5 V på, slik at vi slipper å bruke en Arduino som strømkilde.

## Utviklingsprosessen

### Lodding og montering

<p align="center">
  <img src="bilder/01-lodding.jpg" width="46%" alt="Lodding av komponenter">
  <img src="bilder/04-montert-kretskort.jpg" width="46%" alt="Montert kretskort">
</p>

### Innkapsling og testing

<p align="center">
  <img src="bilder/06-montering-i-kapsling.jpg" width="46%" alt="Montering i kapsling">
  <img src="bilder/07-testing.jpg" width="46%" alt="Testing av kretskortet">
</p>

## Teknisk dokumentasjon

Vi brukte Karnaugh-diagrammer til å forenkle logikken. Den ferdige kretsen bruker 14 NAND-porter fordelt på fire 74HC00-brikker. Her ligger sannhetstabellen, utledningene og KiCad-filene.

![Systemoversikt](dokumentasjon/blokkdiagram.svg)

| Dokumentasjon | Innhold |
|---|---|
| [Digital logikk](dokumentasjon/digital-logikk.md) | Sannhetstabell, Karnaugh-diagrammer og boolske uttrykk |
| [Kretsskjema (PDF)](kretsskjema.pdf) | Originalt elektrisk kretsskjema |
| [KiCad-filer](kicad/) | Kretsskjema og PCB-design |
| [Prosjektbilder](bilder/) | Produksjon og testing |

---

Utviklet som et gruppeprosjekt ved OsloMet.
