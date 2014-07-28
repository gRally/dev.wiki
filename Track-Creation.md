Piccola guida per creare i tracciati da 3ds Max ed esportarli per gRally.

Esportare tutto quanto segue nella stessa cartella; 

###trackDriveable
creare il file trackDriveable.grog esportando tutte le mesh che possono essere _'calpestate'_ dalla vettura: questo comprende la strada, il bordo strada ed eventualmente i prati dove si può 'tagliare' . 

###trackCollidable
creare il file trackCollidable.grog esportando tutte le mesh che possono essere _'colpite'_ dalla vettura: ad esempio i muri, case (vicino alla strada). 

###trackGraphics
creare il file trackGraphics.grog esportando tutte le mesh che devono essere solamente _'visibili'_ e non influenzano le collisioni: ad esempio alberi o oggetti lontani dalla sede stradale. 

###trackPaged
creare il file trackPaged esportando tutte le istanze di un determinato oggetto ricordandosi di includere anche l'oggetto _'padre'_ nella fase di export.
> Ricordarsi di disattivare l'opzione shared vertex dell'exporter

##Environment
per gestire l'environment _(montagne di sfondo e erba di sfondo)_ adesso è configurabile: 

Aggiungere dentro **track.xml** il seguente nodo sotto Scene: 
```xml
<Environment texture="BKA.dds" repeats="1" height="1" offset="0" />
```
dove:
* texture: il nome della texture nuova da inserire: (se si mette la texture dentro textures, inserire come valore
```ini
texture="textures/TextureName.dds"
```
* repeats: il numero di volte che viene ripetuta la texture;
* height: la scala verticale: 1 è come il vecchio, se si mette 1.5 è alta una volta e mezza, ecc...
* offset: lo spostamento in alto di tutto l'environment

###Materiali
prefisso **dcl** nel nome del materiale _(materiali con canale alpha)_ per scritte su asfalto, transizioni erba/asfalto, cemento/asfalto, cemento/erba etc etc
