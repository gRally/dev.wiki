Piccola spiegazione della generazione dell'erba runtime.

Dal **gTrackEditor** dopo aver caricato la prova premere Tools > Map Track per generare le immagini del tracciato visto dall'alto necessarie per la gestione dell'erba:

![](http://i.imgur.com/boyQUhz.png)

Nel messagebox inserire il nome dell'istanza dell'erba *(in questo caso ho messo **grass1**)*

![](http://i.imgur.com/XdBkX3v.png)

Completata l'elaborazione viene creata la cartella **densityMaps** con all'interno dei files .png:

![](http://i.imgur.com/rbnkGyu.png)

Ogni immagine rappresenta un pezzo di tracciato pari a 1024 mq ed è un'immagine di 2048 pixels, in pratica ogni pixel è mezzo metro.

A questo punto è necessaria una piccola elaborazione delle immagini, sia per ridurle come dimensione dove non è necessaria una precisione elevata *(nell'esempio, grass1_0_2, grass1_1_0, grass1_1_1, grass1_1_2 possono essere ridotte drasticamente, anche tipo 16x16, perchè o sono completamente trasparenti, quindi non viene generata l'erba o hanno un pezzo lontano dal tracciato)*.

Inoltre si può *(o si deve)* lavorare sulla trasparenza: ad esempio, la strada bisogna cancellarla, altrimenti l'erba viene piantata anche sulla strada, come le rocce, ecc...

il **gTrackEditor** oltre a generare le mappe, genera o modifica il file **objects.xml**:

```xml
<xml>
  <Grass 
      name="grass1" 
      material="grmGrassWhite" 
      page="25" 
      useColorMap="true" 
      densityMap="grass1" 
      density="1" 
      box="-7498.458 -5896.733 4904.742 8504.083" 
      min="1.5 0.8" 
      max="1.8 1.2" 
      distance="0.4" 
      distanceAbs="false"
  />
</xml>
```

* **name**: il nome, di default è quello che abbiamo scritto nel messagebox, ma si può anche cambiare.
* **material**: il materiale del ciuffo d'erba, di default mette **grmGrassWhite** che è il ciuffo bianco, che viene poi colorato in base alla mappa. Se si vuole utilizzare un materiale specifico (con una sua determinata texture) occorre usare lo stesso nome del materiale creato (ed esportato) all'interno del programma di modellazione 3d oppure aggiunto manualmente, rispettando i dovuti parametri, nel file "graphics.mat"
* **page**: la dimensione della pagina: 25 significa che runtime vengono generati n quadrati di 25mq per volta. più il numero è basso più la scena viene dettagliata, anche come diversità di densità, ma vengono anche create tante pagine, più il numero è alto, più ci impiega tempo a generare l'erba e la scena viene meno dettagliata ma si hanno meno pagine da gestire. :warning: **da trovare i valori corretti**.
* **useColorMap**: se true l'erba viene colorata in base al colore della mappa.
* **densityMap**: il prefisso delle mappe *(il nome scritto nel messagebox che poi è il prefisso dei files png)*.
* **density**: il numero di erba a metro quadro. Questo valore può venire ridotto in base alla trasparenza: se ad esempio ho un pezzo con trasparenza al 50% e density=1, ottengo per quel riquadro una densità di 0.5, sempre che la pagina in questione stia dentro il riquadro con trasparenza al 50%.
* **box**: i limiti della scena, per allineare le mappe png con il 3d, viene creato automaticamente.
* **min**: larghezza e altezza minima del ciuffo d'erba.
* **max**: larghezza e altezza massima del ciuffo d'erba *(nell'esempio quindi avremo i ciuffi di dimensione random compresa come altezza tra 0.8m e 1.2m e come larghezza tra 1.5m e 1.8m
* **distance**: la distanza massima di renderizzazione dell'erba. se **distanceAbs** è false è relativa al **view_dist** impostato in configurazione, quindi in questo caso il 40% della distanza totale. se **distanceAbs** è true invece, il valore è assoluto *(ad esempio si mette 300 e renderizza per 300 metri).
* **distanceAbs**: vedi sopra :)