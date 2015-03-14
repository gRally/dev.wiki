Per abilitare alcune caratteristiche particolari, occorre usare alcuni prefissi/suffissi da usare nei nomi degli oggetti o dei materiali a seconda della caratteristica da abilitare.

Di seguito alcuni prefissi/suffissi attualmente utilizzabili.



**Disabilitare la generazione dell'ombra proiettata ( Cast shadows ON/OFF)**

Per disabilitare il "cast shadows" di uno oggetto occorre aggiungere al nome della mesh il suffisso "_nsh".
Questa opzione, in fase di esportazione, scrive nel file ".grog" castShadows="false".
Esempio: 
- nome dell'oggetto nel programma di modellazione "albero"
- aggiungo il suffisso "_nsh": "albero" + "_nsh" = "albero_nsh"
- esporto e nel file (per esempio) graphics.grog troverò:

  entity name="albero_nsh" id="5" meshFile="meshes/albero_nsh.mesh" castShadows="false" 




**Definire un materiale "decal"**

Un materiale "decal" lo si imposta usando il prefisso "dcl_" davanti al nome del materiale.
Questo materiale non genera ombre.
Esempio: 
- nome del materiale nel Material editor "erba_bruciata"
- aggiungo il prefisso "dcl_": "dcl_" + "erba_bruciata" = "dcl_erba_bruciata"




**Definire la modalità di miscelazione tra due mappe per i materiali associati agli oggetti che usino il "Vertex Paint" come sistema di miscelazione.**

Una volta "dipinto" l'oggetto con il modificatore "Vertex Paint", si può definire con quale modalità la mappa di Vertex Color deve miscelarsi con la mappa di base.
Per fare questo occorre utilizzare una mappa "Composite" con la mappa di base sul layer 0, si aggiunge un layer e si assegna una nuova mappa "Vertex Color".
A questo punto occorre definire se la mappa "Vertex Color" deve essere "aggiunta" o "moltiplicata" alla texture di base.
Per fare questo scrivere il prefisso "add_" o "mul_" nel nome della mappa "Composite".


**Disabilitare la possibilità di ricevere le ombre**

Individuare nel file "graphics.mat" il materiale assegnato all'oggetto (o agli oggetti) al quale vogliamo togliere la possibilità di ricevere ombre.
Aggiungere nella definizione del materiale il seguente codice:   receives_shadows false



**Abilitare l'opzione 2 Sided**

Individuare nel file "graphics.mat" il materiale assegnato all'oggetto (o agli oggetti) al quale vogliamo abilitare l'opzione 2 Sided.
Aggiungere nella definizione del materiale il seguente codice:   cull_hardware none