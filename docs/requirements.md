# Produktkrav

## Mål
Skapa en Apple Watch 11-app som hjälper till att genomföra fotbollsträningar med tidsstyrda övningar och enkel navigering mellan övningar.

## Funktionella krav

### Träningspass
- Användaren kan skapa ett träningspass.
- Varje träningspass har ett namn och en total längd i minuter.

### Övningar
- Varje träningspass kan innehålla flera övningar.
- Varje övning har:
  - Titel
  - Beskrivning
  - Tid (minuter)
- Övningarna har ett ordningsnummer baserat på sin position i listan.

### Genomförande
- När träningspasset startar startar en nedräkning för aktuell övning.
- Aktuell övning visar ordningsnummer och titel.
- En progressbar visas bakom titeln och fylls upp när övningens tid går ut.
- Nästa övning startas först när användaren bekräftar med en bockknapp till höger.

### Feedback
- När träningspasset är slut kan användaren lämna feedback.
- Feedback kan skrivas via tangentbord eller dikteras.

## Icke-funktionella krav
- Designen ska vara optimerad för Apple Watch 11.
- Interaktioner ska fungera med en hand och vara snabba att förstå.
