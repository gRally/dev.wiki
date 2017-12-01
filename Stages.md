:warning: **This guide is still under construction.**


### Prerequisites
To start creating a stage you need these things:
* 3d studio max
* Unity3d *(currently we use Unity 2017.1)* https://unity3d.com/
* gStageEditor *(an asset for unity3d)* https://github.com/gRally/gStageEditor/releases
* this script for 3d studio to export a spline for the road https://gist.github.com/ghiboz/005d72b6eec3a75bc000


### Unity3d
Here is a short explanation for the Unity3d development environment.

![](img/stage_Unity_2016-07-24_09-32-41.png)

 1. Insert the name of the project;
 2. Insert the folder where your project is stored in;
 3. Make sure if **3D** is selected;
 4. Disable **Unity Analytics**;
 5. Click **Create project**;

The first thing I suggest to do when Unity3d is launched is to configure the panels like this:

![](img/stage_Unity_2016-07-24_09-37-50.png)

 1. The **Scene** panel (<kbd>CTRL</kbd>+<kbd>1</kbd>). Here is the editing scene, where you can see your objects, select, move, etc..
 2. The **Game** panel (<kbd>CTRL</kbd>+<kbd>2</kbd>). Here is shown your game when is launced clicking play.
 3. The **Console** panel (<kbd>CTRL</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd>). Here you can see the errors, warnings or message of your game.
 4. The **Hierarchy** panel (<kbd>CTRL</kbd>+<kbd>4</kbd>). Here you can see the tree view of your scene.
 5. The **Project** panel (<kbd>CTRL</kbd>+<kbd>5</kbd>). Here you can see the folder of your project *(the same folder/files that you see in windows explorer into the folder choosen in point 2 of the step before.)*.
 6. The **Inspector** panel (<kbd>CTRL</kbd>+<kbd>3</kbd>). When you select a **GameObject** this panel have all the properties of the object to see and edit.

The Unity **GameObject** is the general name of a thing that you place into a scene: can be a light, a camera, a 3d mesh or some other.


### gStageEditor
The first thing to do is to install **gStageEditor** package: download from the [[Prerequisites|Stages#prerequisites]] section at the top of this page.

After from Unity3d go to <kbd>Assets</kbd> -><kbd>Import Package</kbd> -><kbd>Custom Package..</kbd> and choose the file downloaded:

![](img/Unity_2017-07-12_11-18-53.png)

Make sure to have all the items checked and click **Import**.

now you have a new folder called **gStageEditor** into your Assets folder:

![](img/Unity_2017-07-12_11-25-39.png)

#### 1. Prepare the workplace
After the installation the first thing to do is to prepare the workplace with all the workaround needed to complete the stage;

To do this, simply go to the `gRally` Menu:

![](img/chrome_2017-07-12_11-28-41.png)

and click (1) <kbd>Create Default stage data</kbd> that create the file `Stage.data` that contains some info about the stage, like the latitude, longitude and the default surface library;

After click (2) <kbd>Create main, stage and layout0 scenes</kbd> to create and populate the 3 basic scenes needed to have a working stage for **gRally**;

![](img/Unity_2017-07-12_11-32-23.png)

so you have the 3 scenes in the Hierarchy, you just need to add the 3d stuff into these scenes;
* **main** scene: This is the main scene, will not be exported, in this scene it's inserted a camera, a light and some GameObject needed to place the cameras around the stage;
* **stage** scene: This is the 'biggest' scene, must contain all the 3d things used for all the layouts of the stage, so, all the terrains, roads, objects must be placed here
* **layout0** scene: The stage needs at least one layout _(you can add some other layouts from the menu)_, inside it's contained the path of the layout, the camera info, and all the 3d that is only needed in the layout, for example, the marshall zone at the start of the stage, must be placed here, 'cause in the hypothetical layout1 _(reverse of layout0)_ the marshall zone will be in another place.