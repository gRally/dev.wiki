## Piccole info su Unity.

 > Premessa:
Unity l'ho usato poco un po' di tempo fa: quello che scrivo è quello che ricordo e che ho imparato: quindi è tutto da prendere con le pinze ed eventualmente completare questa pagina.

### Terminologia:
In questa sezione cerco di fornire info sulla terminologia usata in unity.

#### Asset:
Con asset si intendono tutte le cose che servono per creare una scena: una texture è un asset, una mesh, uno script...

#### GameObject:
Il gameobject è un oggetto nella scena al quale puoi attaccarci uno script, una mesh, una collisione, ecc...

### Creazione di un progetto (per tracciato):
Lanciare unity editor e selezionare `New Project`:
![](img/Unity/NewProject.png)

 1. Selezionare la cartella base dove creare il progetto
 2. Selezionare il nome del progetto *(questo crea una sottocartella)*
 3. Se si vogliono inserire degli asset già acquistati o standard cliccare questo:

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

 Premere CTRL+S e salvarla: chiamandola track, ma va benissimo qualsiasi nome! *(di default propone nella cartella assets: va bene così!)*

 ![](img/Unity/Scena.png)

 Ora siamo pronti ad importare il tracciato in fbx all'interno della nostra scena: come facciamo?

 #### Import delle mesh:
  * Trascinare la mesh .fbx dentro gli assets *(come già detto, è uguale a farlo dentro uniti o da explorer)*

  ![](img/Unity/Import01.png)

ho trascinato i 2 fb main graphics e main collision, mi ha creato direttamente la cartella Materials.

Una volta importati gli fbx selezioniamoli uno ad uno e amdiamo a dirgli di usare il materiale della mesh e non quello del nome della texture principale:

 1. Selezioniamo il fbx.
 2. Come Material Naming impostiamo **From Model's Material**.
 3. Premiamo Apply.
![](img/Unity/Import02.png)

#### Import delle textures:
Unity non digerisce bene i dds, soprattutto per le normal textures: io ho quindi convertito le textures in png, ho creato una cartella dentro `Assets` chiamata `Textures` e ho messo dentro tutte le textures **.png**:


![](img/Unity/Import03.png)

#### Inserimento nella scena:
A questo punto abbiamo tutto: inseriamo nella scena l'fbx grafico, lo selezioniamo da assets e lo trasciniamo nella scena:

![](img/Unity/Import04.png)
Trascinato l'asset, vediamo nella scena a sinistra che le mesh sono importate, a destra nell'inspector vedo che è posizionato a 0.0.0, quindi tutto a posto!!

#### Creazione delle collisioni:
Al momento quello che sto usando è avere 2 collisioni distinte: una che verrà poi passata all'engine fisico che è fatta dalle mesh collision già presenti in ogre, mentre l'altra, solamente per Unity, per permettere ai tools ecc, di far collidere gli oggetti. vediamo come definire la collisione di una mesh:

 * Selezioniamo la mesh o le mesh da definire la collisione:
 ![](img/Unity/Collision01.png)
 * Dal menu facciamo **Component->Physics->Mesh Collider**, in questo modo viene generata una collisione statica per ogni mesh, vediamo che ha funzionato perchè appare come proprietà il mesh collider:
 ![](img/Unity/Collision02.png)

 #### Giochiamo: inseriamo il character controller:
Trasciniamo il FpsController nella scena, in un punto qualsiasi, che sia sopra il tracciato ovviamente:
![](img/Unity/Game01.png)
ora se premiamo il tasto **Play Game** ![](img/Unity/Game02.png) viene lanciata la scena in modalità game e con le frecce muoviamo il nostro fantomatico omino, con shift corriamo, con spazio saltiamo e con il mouse cambiamo direzione.. ma è tutto bianco! dobbiamo inserire le textures!!!

#### Textures ai materiali:
Per inserire una texture possiamo selezionare il materiale dalla cartella materials ed andare a cambiare lo shader con le proprie proprietà oppure farlo partendo dalla mesh:
 * Seleziono la mesh dalla scena:
 ![](img/Unity/Texture01.png) e vedo che l'oggetto Road_Conn_nsh ha come materiale Concrete01
 * espandiamo il materiale cliccando sulla freccia:
 ![](img/Unity/Texture02.png)
 e vedo che ha come shader **Standard** *(cioè è lo standard PBR)* e ha tutta quella serie di opzioni..
 * Cliccando su Albedo ad esempio, vado a selzionare la texture diffuse, mi si apre la finestra con tutte le textures dentro Assets e scelgo quella che mi serve:
 ![](img/Unity/Texture03.png)
 * Ecco qui: una prima texturizzata è fatta!
 ![](img/Unity/Texture04.png)
