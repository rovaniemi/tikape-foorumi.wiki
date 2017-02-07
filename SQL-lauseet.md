## Kategoria
>`CREATE TABLE Kategoria (id integer PRIMARY KEY, nimi varchar(200) NOT NULL, kuvaus varchar(500) NOT NULL)`;
 
## Keskustelu
>`CREATE TABLE Keskustelu (id integer PRIMARY KEY, otsikko varchar(200) NOT NULL, aika timestamp NOT NULL, kategoria integer NOT NULL, FOREIGN KEY (kategoria) REFERENCES Kategoria(id));`


## Viesti
>`CREATE TABLE Viesti(id integer PRIMARY KEY, viesti varchar(5000) NOT NULL, aika timestamp NOT NULL, keskustelu integer NOT NULL, kategoria integer NOT NULL, FOREIGN KEY (keskustelu) REFERENCES Keskustelu(id), FOREIGN KEY (kategoria) REFERENCES Kategoria(id));`
