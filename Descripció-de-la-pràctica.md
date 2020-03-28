# Introducció
Aquesta pràctica l'hem fet en un equip format per l'Eva Solernou i el Marcos Lacasa.
Inicialment vam plantejar fer scrapping de la web de licitacions públiques de l'estat, però la presència de formularis i de contingut protegit va dificultar molt la pràctica i la vam descartar per buscar-ne una més fàcil per començar.

Vam fer el web scrapping de la web reservoirbirds.com  (de contingut estàtic) sense problemes, i un cop assolida aquesta fita vam plantejar l'scrapping sobre una web amb contingut dinàmic: girocleta.cat. 

Tenim per tant dos scrappings en comptes d'un, de manera que respondrem les preguntes específiques que es demanen a la pràctica per cadascun d'ells.

# www.reservorbirds.com
### 1. Context


### 2. Títol


### 3. Descripció del dataset


### 4. Representació gràfica


### 5. Contingut


### 6. Agraïments


### 7. Inspiració


### 8. Llicència


### 9. Codi


### 10. Publicació del dataset a Zenodo


### 11. DOI del dataset a Github

# www.girocleta.cat
### 1. Context
La ciutat de Girona té un servei de bicicleta compartida anomenat 'Girocleta'. A la pàgina web del servei es mostra un mapa de la ciutat amb la ubicació de les estacions i la disponibilitat de bicicletes i aparcaments.

La informació recollida en aquesta pràctica correspon a les dades que es mostren a la web en clicar cada estació: nom, adreça, bicicletes lliures i aparcaments lliures. 

Donat que el servei està en ús, les dades variaran en el temps. La pràctica consisteix en elaborar el codi per a fer el web scrapping, però més enllà d'aquesta assignatura es pretén completar el projecte registrant les dades en una base de dades periòdicament, mitjançant l'execució programada de l'script, per tal de poder tenir un històric d'ús del servei.

### 2. Títol
Girocleta: disponibilitat del servei a cada estació.

### 3. Descripció del dataset
El dataset obtingut té 21 files, una per cada estació de bicicletes.
Per cadascuna d'elles es registra el nom de l'estació, l'adreça, la quantitat de bicicletes lliures, el número d'aparcaments lliures i les coordenades geogràfiques de l'estació.
És per tant un dataset de 21 files i 4 columnes.
Quan es realitzi la programació automatitzada del web scrapping caldrà introduir una columna que registri el moment de captura de les dades.  

### 4. Representació gràfica


### 5. Contingut
Com hem comentat abans, el dataset recull l'estat de totes les estacions de la Girocleta en el moment en que s'ha executat l'script.

Descripció de cada camp:
* Estació: _string_ amb el número i nom de l'estació
* Adreça:  _string_ amb l'adreça de l'estació
* Bicicletes lliures: enter (quantitat de bicicletes disponibles)
* Aparcaments lliures: enter (quantitat d'aparcaments disponibles) 
* Coordenades: _string_ amb el format 'latitud,longitud' de l'estsació

La recollida de les dades s'ha fet 

### 6. Agraïments


### 7. Inspiració


### 8. Llicència


### 9. Codi


### 10. Publicació del dataset a Zenodo


### 11. DOI del dataset a Github

