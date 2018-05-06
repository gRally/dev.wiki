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

Troverete questa schermata dove potete aprire altri progetti, vedere la cronologia dei progetti aperti fino ad ora e avete la possibilità di crearne di nuovi.
![Unity start](/img/gStageEditor/Unity_start.jpg)<br>
Selezionate "new" e impostate il progetto 3D con il nome e la posizione che preferite
![Unity new](/img/gStageEditor/Unity_new.jpg)<br>

Una volta completata la fase iniziale, andate nel menu "Assets"<br>
![](img/gStageEditor/menuAsset.jpg)

Selezionate "Import Package"<br>
![](img/gStageEditor/ImportPackage.jpg)

Nella nuova finestra andate a cercare il file "gStageEditor_xxxxx.unitypackage" che avete precedentemente scaricato, selezionatelo e cliccate su "Apri".
Dopo che Unity avrà importato tutto quanto, troverete nel menu in alto una nuova voce "gRally"<br><br>

![](img/gStageEditor/menu_grally.jpg)

Troverete nella cartella Assets una nuova cartella gStageEditor

![](img/gStageEditor/cartella_gstageEditor.jpg)

contenente tutto il necessario per la definizione ed esportazione della prova speciale.

Ora andate nel menu "gRally" e selezionate come da ordine suggerito:
1. Create Layers
2. Create default stage data
3. Create main, stage and layout0 scenes
Il  quarto punto serve per aggiungere un layout, per ora è sufficiente utilizzarne uno solo, una volta compreso l'utilizzo del singolo layout, i successivi andranno aggiunti tramite quel comando e impostati secondo le necessità.

A questo punto dovreste avere una situazione simile
![](img/gStageEditor/first_scenes.jpg)

La scena "Main" non viene esportata nel gioco. Consigliamo di utilizzarla per fare le vostre prove senza che queste vengano esportate, per fare backup di gameobject o per mettere eventuali oggetti di controllo come già attualmente gRally fa, ad esempio con il gameobject "DebugPhys" che permette di testare nell'editor la risposta estetica dei materiali fisici di gRally alle diverse condizioni.


A questo punto vorrete importare la vostra prova speciale che avete creato con il vostro programma di modellazione preferito.
E' sufficiente esportare in formato FBX (Unity può importare anche altri formati 3d come 3ds o Obj, suggeriamo comunque di utilizzare FBX) salvando i file all'interno della cartella "Assets" del vostro progetto di Unity.
Consigliamo ovviamente di crearvi sotto cartelle per aiutarvi nell'organizzazione del progetto, non essendo per noi importante come siete abituati voi, potete fare come preferite.
Unica attenzione che vi chiediamo e di lasciare la cartella "gStageEditor" così come la trovate, sarà più facile per noi anche darvi una mano in caso di aiuto.

Abbiamo preparato una veloce prova speciale d'esempio che vi permette di seguire passo passo questa guida.
Questo è il file in formato FBX 

Dopo aver salvato le geometrie del mio primo km nella cartella "Assets/Meshes", apro il progetto e mi trovo in questa situazione

![](img/gStageEditor/unity_meshes.jpg)


Aggiungo le mesh che compongono il primo km nella scena "stage"
![](img/gStageEditor/unity_add_meshes.jpg)

1al pannello "hierarchy" notetere che dentro alla scena "stage" ho 3 2ameobject: 
"1km" è quello che fa riferimento al file FB3 che ha lo stesso nome
"grass001" e "road" fanno riferimento alle geometrie corrispondenti

Selezioniamo i due gameobject corrispondenti alle nostre due geometrie, andiamo sul pannello "inspector" , nella parte alta a dx troviamo l'opzione "layer", selezioniamo "COLLISION".
Ora aggiungiamo i due materiali fisici: erba e asfalto.
Selezioniamo la cartella "Assets" , tasto dx e creiamo una cartella "Materials" .
![](img/gStageEditor/unity_create_folder.jpg)

Dentro alla cartella "Materials" creiamo i due materiali.
Tasto dx ->Material
![](img/gStageEditor/unity_create_materials.jpg)

Lo nominiamo "grass", ora nell'inspector vedo il materiale standard di Unity. Dobbiamo cambiarlo e associare il nostro materiale fisico.
Vado nell'inspector e appena sotto al nome del materiale trovo la voce "shader" e dal menu a tendina seleziono la categoria "gRally"-> PhysRoadv2
![](img/gStageEditor/unity_shader_physroadv2.jpg)

Ora 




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
