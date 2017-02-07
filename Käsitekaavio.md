## Kategoria
  - id _(int)_ **pk**
  - nimi _(varchar)_
  - kuvaus _(varchar)_

## Keskustelu
  - id _(int)_ **pk**
  - kategoria **fk**
  - otsikko _(varchar)_
  - aika _(timestamp)_

## Viesti
  - id _(int)_ **pk**
  - keskustelu **fk**
  - kategoria **fk**
  - viesti _(varchar)_ 
  - aika _(timestamp)_

## Käsitekaavio kuvana

![](http://yuml.me/80e55825)