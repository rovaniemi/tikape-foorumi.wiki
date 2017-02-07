## Kategoria
  - Id _(int)_ **pk**
  - nimi _(varchar)_
  - kuvaus _(varchar)_

## Keskustelu
  - kategoria **fk**
  - Id _(int)_ **pk**
  - otsikko _(varchar)_
  - aika _(timestamp)_

## Viesti
  - keskustelu **fk**
  - viesti _(varchar)_ 
  - aika _(timestamp)_

## Käsitekaavio kuvana

![](http://yuml.me/80e55825)