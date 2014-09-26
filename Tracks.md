promemoria per la creazione dei tracciati.

# FileSystem
Sotto la cartella *Data\Tracks\* si ha una cartella per ogni singolo tracciato.

:warning: Il nome **non** deve contenere spazi.

Dentro la cartella del tracciato c'è questa seguente struttura:
* :open_file_folder: [[meshes|tracks#meshes]]
* :open_file_folder: [[collisions|tracks#collisions]]
 * :page_facing_up: [[collision.mat|tracks#collisionmat]]
* :open_file_folder: [[textures|tracks#textures]]
* :open_file_folder: [[layoutX|tracks#layoutx]]
 * :open_file_folder: [[collisions|tracks#collisions-1]]
   * :page_facing_up: [[collision.mat|tracks#collisionmat-1]]
 * :page_facing_up: [[layout.xml|tracks#layoutxml]]
 * :page_facing_up: [[graphics.grog|tracks#graphicsgrog]]
 * :page_facing_up: [[graphics.mat|tracks#graphicsmat]]
* :page_facing_up: [[track.xml|tracks#trackxml]]
* :page_facing_up: [[graphics.grog|tracks#graphicsgrog-1]]
* :page_facing_up: [[graphics.mat|tracks#graphicsmat-1]]

## meshes
Cartella dove sono contenute tutte le mesh grafiche del tracciato

## collisions
Cartella dove sono contenute tutte le mesh fisiche base del tracciato 

### collision.mat
File contenente i materiali fisici per la parte fisica base del tracciato

## textures
Cartella dove sono contenute tutte le textures del tracciato

## layoutX
Sottocartella relativa al layout *(almeno il layout0 deve esserci)*

### collisions
Cartella dove sono contenute tutte le mesh fisiche aggiuntive relative al layout

#### collision.mat
File contenente i materiali fisici per la parte fisica aggiuntiva del layout

### layout.xml
File di configurazione del layout

### graphics.grog
File contenente le mesh di riferimento per la parte grafica aggiuntiva del layout

### graphics.mat
File contenente i materiali per la parte grafica aggiuntiva del layout

## track.xml
File di configurazione del tracciato

## graphics.grog
File contenente le mesh di riferimento per la parte grafica del tracciato

## graphics.mat
File contenente i materiali per la parte grafica del tracciato