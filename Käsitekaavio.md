## Kategoria
  - Id _(int)_ **Pk**
  - nimi _(Varchar)_
  - kuvaus _(Varchar)_

## Keskustelu
  - kategoria **Fk**
  - Id _(int)_ **Pk**
  - otsikko _(Varchar)_
  - aika _(Timestamp)_

## Viesti
  - keskustelu **fk**
  - viesti _(varchar)_ 
  - aika _(timestamp)_