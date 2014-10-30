> Promemoria per la nuova gestione delle superfici.

### Stato attuale:
Attualmente il sistema delle superfici lavora così:
nel file **track.xml** e **layoutX/layout.xml** c'è la sezione `<Materials>` che contiene le specifiche fisiche di ogni materiale:

```xml
  <Materials>
    <material name="ASPHALT" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
    <material name="road_base" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
    <material name="road_center" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
  </Materials>
```

l'associazione è fatta direttamente con il materiale grafico della collisione: nel senso che una determinata faccia ha un materiale *(esempio: road_base)* e quindi quando la ruota passa sopra quella faccia prende i valori scritti nell'xml relativi al materiale **road_base**.

### Stato futuro:
Visto che adesso lavoriamo con due **3d** differenti, un **collision** per gestire appunto le collisioni e uno grafico per visualizzare tutto il mondo, abbiamo carta bianca per fare tutto.

#### Reminiscenze di RBR.
RBR aveva un sistema di collisioni cazzuto. aveva una sola texture grafica con annidate le varie textures relative agli oggetti *'driveable'*, cioè quelli dove ci puoi passare con le ruote.

Per la gestione fisica, aveva un file binario dove assegnava una matrice di 16x16 per ogni texture grafica:
![sample](http://i.imgur.com/eO7Jmz7.png)
questo è l'esempio dell'editor wallaby per la gestione della fisicità del percorso: si vede sotto la tex grafica e sopra in semitrasparenza la rappresentazione colorata *(solo per capire)* della fisica.

La mia idea è quella appunto di gestire una cosa simile, ma ovviamente più figa.

Ecco la mia idea: Creare un set di colori che rappresentano i vari materiali fisici *(per il momento facciamo finta che il set sia fisso, poi si vedrà! :D)* e poi associare queste textures alle mesh che formano la collisione.

Fino a qui è esattamente uguale ad adesso ma con il fatto che si ha tutto doppio...

Il passaggio successivo è quello appunto di avere le textures non con il singolo colore *(tutto verde per l'erba, ecc...)* ma riprendere quello che si [faceva con rbr](#reminiscenze-di-rbr)  per poter caratterizzare ai minimi termini la fisica.

Riprendendo un vecchio pezzo di gRally, in questo modo si può usare un canale delle textures *(ne abbiamo addirittura 4!)* per gestire un bump fisico, fratellastro delle normal map, ma che incide sulla fisica della strada, e poi anche altre cose.

A questo punto: domanda per @GenlyAi : il famoso discorso che avevamo parlato da @SydneyMLM sul grip associato alla superficie/ruota, potrebbe essere sensato gestirlo come colore?

Mi spiego meglio spero: canali RGBA:
* il canale R gestisce il tipo di materiale, che poi avrà una tabellina da qualche parte per definire i parametri scritti sopra;
* il canale G gestisce il bump fisico;
* il canale B  ???
* il canale A ???