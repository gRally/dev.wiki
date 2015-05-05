How to create a special stage.

# FileSystem
Inside the *Data\Tracks\* folder, you can find one folder for each special stage.

:warning: The folder name has **not** to have any space.

Inside the special stage folder you can find the following structure:
* :open_file_folder: [[collisions|tracks#collisions]]
* :open_file_folder: [[layoutX|tracks#layoutx]]
* :open_file_folder: [[meshes|tracks#meshes]]
* :open_file_folder: [[textures|tracks#textures]]
* :page_facing_up: graphics.grog
* :page_facing_up: graphics.mat
* :page_facing_up: track.xml

The graphical scene information are inside **graphics.grog**, while the collision layer is inside the **track.xml** file together with the materials.

## collisions
Inside this folder there is everything to manage the collision layer of the special stage:

### :page_facing_up: *.mesh
Mesh Files that include the 3d of the collisions.

:warning: the main *'base'* collision, the one where the tyres are in normal conditions *(means 90% of the cases)'* has to stay in one unique mesh that have the welded vertex.

### :page_facing_up: collisions.mat
Elenco dei materiali usati per la collisione.

:warning: Questo files sarà soggetto a modifiche per la gestione futura dei materiali delle collisioni.

## meshes
Cartella dove sono contenute tutte le mesh grafiche del tracciato

## textures
Cartella dove sono contenute tutte le textures del tracciato.

Sono contenute qui anche le textures relative agli oggetti grafici di ogni layout

## layoutX
Sottocartella relativa al layout *(almeno il layout0 deve esserci)*
* :open_file_folder: collisions
* :open_file_folder: meshes
* :page_facing_up: graphics.grog
* :page_facing_up: graphics.mat
* :page_facing_up: layout.xml

Ogni layout aggiunge alla scena principale sia collisioni fisiche sia elementi grafici.

Le collisioni fisiche dentro ogni singolo layout dovrebbero limitarsi ai blocchi del percorso *(esempio: un layout ad un incrocio svolta a sinistra e l'altro a destra, in questo caso la collisione fisica del layout è il muro invisibile che blocca la strada **non** da percorrere)*.

Gli elementi grafici sono, come per la scena principale, elencati nel **graphics.grog** e salvati nella sottocartella **meshes**.
Questi, come per le collisioni fisiche dovrebbero limitarsi alla rappresentazione grafica del blocco del percorso *(nell'esempio precedente, delle balle di paglia, transenne, jersey per far vedere al pilota dove **non** si deve passare)** e alle mesh di inizio e fine prova *(tavolino dei commissari, ecc...)*.

Dentro il file **layout.xml** è contenuta la spline che rappresenta il percorso, le camere per i replay, la configurazione della scena *(cielo, nebbia, environment)* e per il momento i materiali fisici.


# Per esportare singoli oggetti
* Esportare l'oggetto (o gli oggetti) da testare nell'editor scegliendo il layer d'esportazione "Main".
* Esportare una mesh qualsiasi scegliendo il layer d'esportazione "Main" con il flag "Collision" selezionato.
* Esportare un oggetto fittizio (con materiale associato e mappatura) scegliendo il layer d'esportazione "Layout0".
* Esportare una spline qualsiasi scegliendo il layer d'esportazione "Layout0" con il flag "Collision" selezionato.

***

promemoria per la creazione dei tracciati.

# FileSystem
Sotto la cartella *Data\Tracks\* si ha una cartella per ogni singolo tracciato.

:warning: Il nome **non** deve contenere spazi.

Dentro la cartella del tracciato c'è questa seguente struttura:
* :open_file_folder: [[collisions|tracks#collisions]]
* :open_file_folder: [[layoutX|tracks#layoutx]]
* :open_file_folder: [[meshes|tracks#meshes]]
* :open_file_folder: [[textures|tracks#textures]]
* :page_facing_up: graphics.grog
* :page_facing_up: graphics.mat
* :page_facing_up: track.xml

La scena grafica è elencata nel file **graphics.grog**, mentre la collisione base è elencata nel file **track.xml** insieme ai materiali fisici.

## collisions
Dentro questa cartella c'è tutto il necessario per la collisione base del tracciato:

### :page_facing_up: *.mesh
Files mesh contenenti il 3d delle collisioni.

:warning: La collisione *'principale'* cioè quella dove le ruote hanno il contatto in condizioni normali *(nel 90% dei casi la strada quindi)'* deve risiedere su un'unica mesh con i vertici weldati.

### :page_facing_up: collisions.mat
Elenco dei materiali usati per la collisione.

:warning: Questo files sarà soggetto a modifiche per la gestione futura dei materiali delle collisioni.

## meshes
Cartella dove sono contenute tutte le mesh grafiche del tracciato

## textures
Cartella dove sono contenute tutte le textures del tracciato.

Sono contenute qui anche le textures relative agli oggetti grafici di ogni layout

## layoutX
Sottocartella relativa al layout *(almeno il layout0 deve esserci)*
* :open_file_folder: collisions
* :open_file_folder: meshes
* :page_facing_up: graphics.grog
* :page_facing_up: graphics.mat
* :page_facing_up: layout.xml

Ogni layout aggiunge alla scena principale sia collisioni fisiche sia elementi grafici.

Le collisioni fisiche dentro ogni singolo layout dovrebbero limitarsi ai blocchi del percorso *(esempio: un layout ad un incrocio svolta a sinistra e l'altro a destra, in questo caso la collisione fisica del layout è il muro invisibile che blocca la strada **non** da percorrere)*.

Gli elementi grafici sono, come per la scena principale, elencati nel **graphics.grog** e salvati nella sottocartella **meshes**.
Questi, come per le collisioni fisiche dovrebbero limitarsi alla rappresentazione grafica del blocco del percorso *(nell'esempio precedente, delle balle di paglia, transenne, jersey per far vedere al pilota dove **non** si deve passare)** e alle mesh di inizio e fine prova *(tavolino dei commissari, ecc...)*.

Dentro il file **layout.xml** è contenuta la spline che rappresenta il percorso, le camere per i replay, la configurazione della scena *(cielo, nebbia, environment)* e per il momento i materiali fisici.


# Per esportare singoli oggetti
* Esportare l'oggetto (o gli oggetti) da testare nell'editor scegliendo il layer d'esportazione "Main".
* Esportare una mesh qualsiasi scegliendo il layer d'esportazione "Main" con il flag "Collision" selezionato.
* Esportare un oggetto fittizio (con materiale associato e mappatura) scegliendo il layer d'esportazione "Layout0".
* Esportare una spline qualsiasi scegliendo il layer d'esportazione "Layout0" con il flag "Collision" selezionato.