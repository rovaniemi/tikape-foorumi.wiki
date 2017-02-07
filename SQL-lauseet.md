## Kategoria
CREATE TABLE Kategoria(id integer PRIMARY, nimi varchar(200), kuvaus varchar(500));

 
## Keskustelu
CREATE TABLE Keskustelu(id integer PRIMARY KEY, otsikko varchar(200), aika timestamp, FOREIGN KEY (kategoria) REFERENCES Kategoria(id));


## Viesti
CREATE TABLE Viesti(viesti varchar(5000), aika timestamp, FOREIGN KEY (keskustelu) REFERENCES Keskustelu(id));
