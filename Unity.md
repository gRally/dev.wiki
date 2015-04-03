## Piccole info su Unity.

 > Premessa:
Unity l'ho usato poco un po' di tempo fa: quello che scrivo è quello che ricordo e che ho imparato: quindi è tutto da prendere con le pinze ed eventualmente completare questa pagina.

### Terminologia:
In questa sezione cerco di fornire info sulla terminologia usata in unity.

#### Asset:
Con asset si intendono tutte le cose che servono per creare una scena: una texture è un asset, una mesh, uno script...

#### GameObject:
Il gameobject è un oggetto nella scena al quale puoi attaccarci uno script, una mesh, una collisione, ecc...

### Ambiente:


### Creazione di un progetto (per tracciato):
Lanciare unity editor e selezionare `New Project`:
![](img/Unity/NewProject.png)

 1. Selezionare la cartella base dove creare il progetto
 2. Selezionare il nome del progetto *(questo crea una sottocartella)*
 3. Se si vuole inserire degli asset già acquistati o standard cliccare questo:

![](img/Unity/character.png)
Importiamo anche l'asset package `Characters`, poi vi spiego perchè :grin:
![](img/Unity/Editor.png)
Io l'editor ce l'ho così: dove:
 1. Il contenuto del progetto => tutti gli assets. per inserire assets nel progetto si può trascinare il contenuto in quella posizione oppure copiare l'asset nella cartella Assets **(:warning: è possibile creare cartelle e sottocartelle a piacimento)**
 2. Selezionando un gameobject si vedono e si editano le proprietà
 3. I gameobject presenti nella nostra scena.
 4: La finestra principale dentro `Scene` puoi muoverti, muovere i gameobject, dentro `Game` lanci direttamente il game.

Prima operazione da fare è salvare la scena:
 > **SCENA**:
 Per scena nel nostro caso del tracciato ne basta una, ma in ampie vedute è da considerarsi come un livello di gioco, ogni livello ha la propria scena.

 Premere CTRL+S e salvarla (di default propone nella cartella assets: va bene così!)
 ![](img/Unity/Scena.png)
