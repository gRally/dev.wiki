In questa pagina troverete una guida per importare in gRally la vostra prima prova speciale.
Prima di modellare anche un solo vertice, occorrono alcune informazioni generali di base.

gRally utilizza Unity come motore di gioco e per questo motivo la creazione di una prova speciale passa necessariamente da esso, oltre che ovviamente dalla conoscenza dei vari software per la creazione di contenuti 3d e texture.<br>
Unity è un motore di gioco scaricabile e utilizzabile gratuitamente, con un ampia documentazione ufficiale e non, sia testuale che video.  
Attualmente utilizziamo la versione 2017.4.1f1 che fa parte delle versioni definite Long Time Support (LTS).

La potete scaricare a questo indirizzo [Pagina di rilascio delle versioni LTS](https://unity3d.com/unity/qa/lts-releases?_ga=2.43801829.1796183212.1525502446-297794404.1510949832) da dove potete scegliere la versione da utilizzare.
Per semplicità questo è [link diretto all'eseguibile dell'installer](https://download.unity3d.com/download_unity/9231f953d9d3/UnityDownloadAssistant-2017.4.1f1.exe?_ga=2.44372196.1796183212.1525502446-297794404.1510949832)

In questa guida non tratteremo in modo specifico argomenti sull'utilizzo di Unity, pertanto vi consigliamo di prendere dimestichezza con l'interfaccia e con il programma utilizzando le risorse ufficiali messe a disposizione.<br>
Le potete trovare a questo indirizzo [https://unity3d.com/learn/tutorials](https://unity3d.com/learn/tutorials)

Consigliamo di dare un'occhiata ai video della sezione ["interface&essentials"](https://unity3d.com/learn/tutorials/topics/interface-essentials).

Una volta installato il software occorre aggiungere all'editor di Unity gli strumenti che abbiamo sviluppato per gestire la prova speciale (materiali fisici, gestione dei tempi, informazioni generali sulla PS, gestione delle camere).
Questi sono recuperabili a questo indirizzo [gStageEditor](https://github.com/gRally/gStageEditor/releases).
E' semplicemente necessario scaricare il file "gStageEditor_xxxxx.unitypackage" con il numero di versione più alto (solitamente si trova sempre come primo) che trovate scorrendo la pagina.

Una volta scaricato (non importa la posizione sul vostro HD), aprite Unity.<br>
Andate nel menu "Assets"<br>
![Menu Assets](https://i.imgur.com/ldU9MNy.jpg)<br>
Selezionate "Import Package"<br>
![Import Package](https://i.imgur.com/aHCakKQ.jpg)<br>

Nella nuova finestra andate a cercare il file "gStageEditor_xxxxx.unitypackage" che avete precedentemente scaricato, selezionatelo e cliccate su "Apri".
Dopo che Unity avrà importato tutto quanto, troverete nel menu in alto una nuova voce "gRally"<br><br>
![Voce menu gRally](https://i.imgur.com/AFyPrr3.jpg)<br>



-------------------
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
