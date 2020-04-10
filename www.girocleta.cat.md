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
El dataset representa la disponibilitat de bicicletes compartides a les estacions:
![girocleta ] (https://cloud.amersam.net/index.php/s/apIlEWs0qtxK8Bf)

Les dades s'obtenen d'aquest mapa:
![mapa]  (https://cloud.amersam.net/index.php/s/1zx1uEHqRpp9OmI)

El dataset resultant té aquesta estructura:
![taula]  (https://cloud.amersam.net/index.php/s/M4ro5cj6NCUxK9fC)

### 5. Contingut
Com hem comentat abans, el dataset recull l'estat de totes les estacions de la Girocleta en el moment en que s'ha executat l'script.

Descripció de cada camp:
* Estació: _string_ amb el número i nom de l'estació
* Adreça:  _string_ amb l'adreça de l'estació
* Bicicletes lliures: enter (quantitat de bicicletes disponibles)
* Aparcaments lliures: enter (quantitat d'aparcaments disponibles) 
* Coordenades: _string_ amb el format 'latitud,longitud' de l'estació

La recollida de les dades s'ha fet el 28/3 a les 6h52, però com hem comentat, està pensada per executar-se periòdicament per obtenir un històric de dades.

### 6. Agraïments
El propietari de la web i del servei de la Girocleta és l'Ajuntament de Girona, a qui agraïm la disponibilitat i possibilitat d'accés a les dades.
Les dades obtingudes pertanyen a les pàgines d'accés públic, prèvies a fer login d'usuari. No s'han trobat a la pàgina condicions d'ús de la informació continguda.

### 7. Inspiració
La recollida de les dades de l'estat de les estacions de la Girocleta en un moment donat poden aprofitar-se per a integrar-les en una aplicació mòbil que informi els usuaris sense haver d'entrar al navegador web, guanyant en comoditat i rapidesa d'ús.

Un altre ús interessant és registrar les dades periòdicament, per exemple cada cinc minuts, per poder analitzar amb la informació recollida l'ús del servei: quines estacions es fan servir més, en quins moments, on s'agafen més bicicletes en un moment donat, on se'n deixen més, en quin moment i lloc falten bicicletes o aparcaments, etc.

### 8. Llicència
Aquest projecte es presenta sota la llicència CC0, que equival a no mantenir drets d'autor, facilitant al màxim l'aprofitament de la informació recollida, sigui per usos comercials o no, sense que sigui necessari citar la fonr.

### 9. Codi
El codi s'adjunta a l'arxiu 'girocleta scipt2.ipynb' del projecte.

### 10. Publicació del dataset a Zenodo
El dataset està publicat amb el DOI 10.5281/zenodo.3747283

### 11. DOI del dataset a Github
El dataset està publicat amb el DOI 10.5281/zenodo.3747283
