:warning: **This guide will change according to the development**


### Prerequisites
To start creating a stage you need as following:
* 3dsmax starting from 2012 version 

* Unity3d *(currently we use Unity 2017.4 LTS)* 
  You can download it from here [link to the installer](https://download.unity3d.com/download_unity/9231f953d9d3/UnityDownloadAssistant-2017.4.1f1.exe?_ga=2.44372196.1796183212.1525502446-297794404.1510949832)
  
* gStageEditor *(our asset for unity3d)* https://github.com/gRally/gStageEditor/releases
  This is our asset with tools to define the stage (physical material, split times, general information about the stage, create and manage the replay cameras)
  You have just to download the last one with the higher version number

* this script for 3d studio to export a spline for the road https://gist.github.com/ghiboz/005d72b6eec3a75bc000


### Unity3d
We will not explain how to use Unity3d. We recommend to learn the interface and the basic operations using the official learning resources. You'll find here [https://unity3d.com/learn/tutorials](https://unity3d.com/learn/tutorials)

Strongly recommended to take a look at the ["interface&essentials"](https://unity3d.com/learn/tutorials/topics/interface-essentials) video section.


Now just a quick tour about Unity3d environment.
Start it and you'll see something like this
![Unity start](/img/gStageEditor/Unity_start.jpg)<br>

Click con "New" button and you'll have this
![Unity new](/img/gStageEditor/Unity_new.jpg)<br>

 1. Insert the project name
 2. Insert the folder where you like to store it;
 3. Make sure **3D** template is selected;
 4. Leave OFF  **Enable Unity Analytics**;
 5. Click **Create project**;

Probably when you'll start Unity3d you'll have a different interface layout, don't worry you can rearrange it as you prefere dragging the single panel in the position you feel more confortable.

According to this layout, here a brief panels explanation:

![](img/stage_Unity_2016-07-24_09-37-50.png)

 1. The **Scene** panel (<kbd>CTRL</kbd>+<kbd>1</kbd>). Here is the editing scene, where you can see your objects, select, move, etc..
 2. The **Game** panel (<kbd>CTRL</kbd>+<kbd>2</kbd>). Here is shown your game when is launced clicking play.
 3. The **Console** panel (<kbd>CTRL</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>). Here you can see the errors, warnings or message about everything is running both in editor mode and in game mode.
 4. The **Hierarchy** panel (<kbd>CTRL</kbd>+<kbd>4</kbd>). Here you can see the tree view of your scene with all the gameobjects of the scenes.
 5. The **Project** panel (<kbd>CTRL</kbd>+<kbd>5</kbd>). Here you can see the folders of your project *(the same folder/files hierarchy that you see in windows explorer inside the project root folder you choosen in point 2 of the previous step.)*.
 6. The **Inspector** panel (<kbd>CTRL</kbd>+<kbd>3</kbd>). Here you can see and edit all the **GameObject** properties.

In Unity3d, a  **GameObject** is the name of everything you place into a scene: can be a light, a camera, a 3d mesh or something else.


### gStageEditor
The first thing to do is to install **gStageEditor** package: download from the [[Prerequisites|Stages#prerequisites]] section at the top of this page.

After from Unity3d go to <kbd>Assets</kbd> -><kbd>Import Package</kbd> -><kbd>Custom Package..</kbd> and choose the downloaded file :

![](img/Unity_2017-07-12_11-18-53.png)

Make sure to have all the items checked and click **Import**.

Now you have a new folder called **gStageEditor** into your Assets folder:

![](img/Unity_2017-07-12_11-25-39.png)
:warning: **Please, leave the gStageEditor folder tree as you get from import or future upgrade. It'll be easier for us to help you for any problem about it.**

#### 1. Prepare the workplace
After the installation the first thing to do is to prepare the requisities to define a stage;

To do this, simply go to the `gRally` Menu:

![](img/chrome_2017-07-12_11-28-41.png)

Click on:
1. Create layers
2. Create default stage data
3. Create main, stage and layout0 scenes
About the 4th command, at the moment it's not necessary and it will be used when you'll want to add a stage layout, for example to create a reverse path or to extend/cut the stage.
When you'll complete the first layout and you're ok with everything, you can add a new layout with that command and redo all the layout configuration steps you'll doing now.

The layers you created are useful to define particular functionalities to the gameobjects set with a specific layer.
For example, if you create an object to collide with, you have to select the object, go to the Layers properties and choose "COLLISION"

The  "default stage data" contains some info about the stage, like the latitude, longitude and the default surface library;

The "Create main, stage and layout0 scenes" creates and populates the 3 basic scenes needed to have a working stage for **gRally**;

![](img/Unity_2017-07-12_11-32-23.png)

Now you have 3 scenes in the Hierarchy, you just need to add the 3d stuff into these scenes;
* **main** scene: First thing to remember is that this scene will not be exported.
  As default, you'll find here a Main Camera, a Directiona Light and some GameObject needed to place the cameras around the stage;
* **stage** scene: This is the 'hero' scene, it must contain all the 3d things used as base for all the layouts of the stage, in other words all the elements shared by all the layouts.
  In this scene you'll place all the 3d meshes about roads, trees, objects, terrains and so on.
* **layout0** scene: The stage needs at least one layout _(you can add some other layouts from the menu)_.
  Every layout contains the path of the layout, the camera info, and all the 3d that is only needed in this specific layout, for example, the marshalls zone at the start of the stage, must be placed here, 'cause in the hypothetical layout1 _(reverse of layout0)_ the marshalls zone will be in another place.

Now you're ready to create your first stage.
To help you understanding how to export a stage, we created a FBX file with a simple stage 1km long with just two basic ground meshes: grass and road.
This file is downloadable [here](example_files/1km.zip)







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