### Premessa:
Da quello che ho capito, unity ha già al suo interno un qualcosa per piantumare, mettere erba, ma è tutto legato all'oggetto `Terrain`... adesso, visto che noi non abbiamo il terrain ma delle semplici mesh le strade da percorrere sono 2:
 1. Si convertono le mesh del terreno in `Terrain` *(ci sono degli asset per fare questo, anche uno script free ma non ho ancora provato...)*
 2. Si usa un asset per piantumare qualsiasi mesh: è il caso di **Advanced Foliage Shader v4**.

## Advanced Foliage Shader v4
### Installazione:
Copiare il contenuto della cartella `Advanced Foliage Shader v4` sotto la cartella `Assets` del vostro progetto.

### Utilizzo:
* Creare un `GameObject` vuoto dove verranno poi inserite tutte le piante ed erbe *(è possibile poi farne più di uno, il procedimento è lo stesso...)*
![](img/Unity/Piantumaz01.png)
* Trascinare il componente `GBSettings` nella scena:
![](img/Unity/Piantumaz02.png)
* Premere `CTRL+G` o selezionare dal menu a tendina Geometry Brush->Open Window
![](img/Unity/Piantumaz03.png)
* Appare il Geometry Brush Manager: la prima cosa da fare è trascinare il `GameObject` piantumazione come `Parent Game Object`:
![](img/Unity/Piantumaz04.png)
* Selezionare dal `Project` la mesh che si vuole piantumare e poi cliccare su `Add Selection to Brush` e si vede come `Assigned Objects` il nostro Farn Pre di esempio:
![](img/Unity/Piantumaz05.png)
* Nella scena, cliccare col tasto sinistro per piantumare *(la mesh del terreno deve avere il componente collision mesh)*, con CTRL+ tasto sinistro il cursore diventa rosso e si cancellano.
* Si possono regolare le dimensioni del brush, scala massima e minima ecc...
