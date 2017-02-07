## Kategoria
CREATE TABLE Kategoria(id integer PRIMARY KEY, nimi varchar(200), kuvaus varchar(500));

 
## Keskustelu
CREATE TABLE Keskustelu(id integer PRIMARY KEY, otsikko varchar(200), aika timestamp, kategoria integer, FOREIGN KEY (kategoria) REFERENCES Kategoria(id));


## Viesti
CREATE TABLE Viesti(id integer PRIMARY KEY, viesti varchar(5000), aika timestamp, keskustelu integer, kategoria integer, FOREIGN KEY (keskustelu) REFERENCES Keskustelu(id), FOREIGN KEY (kategoria) REFERENCES Kategoria(id));
