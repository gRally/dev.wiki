:warning: **This guide is still under construction.**


### Prerequisites
To start creating a stage you need these things:
* 3d studio max
* Unity3d *(currently we use Unity 5.6)* http://unity3d.com/
* gStageEditor *(an asset for unity3d)* https://github.com/gRally/dev/blob/master/gStageEditor_20170712.unitypackage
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

Make sure to have all the items checked (1) and click **Import**.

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










### Scenes
One of the cool things of the Unity5 is the multi scene management. We decided to use this to have a better way to manage the stage and the future export.

A simple stage must have 2 scenes to export: the **stage** and **layout0**.

![](img/stage_2016-07-24_09-59-53.gif)

Once we've created the scenes we need to set the AssetBunlde, like the scene name.

![](img/stage_2016-07-24_10-02-21.gif)

Now we add the 2 scenes to the project:

![](img/stage_2016-07-24_10-04-52.gif)

And last but not least we remove the light and cameras from these 2 scenes:

![](img/stage_2016-07-24_10-07-00.gif)

:warning: at the end you see that the 2 scenes have an asterisk, this means that the scene must be saved: press <kbd>CTRL</kbd>+<kbd>S</kbd> and the two scenes are stored.

#### Why 2 scenes?
This question is partially wrong, 'cause you can have more layouts scene into the project, this because the **stage** scene contains the most part of the 3d and no other thing, the **layout0** scene contain the spline of the stage, the signboard for the start/stop etc... the cameras and some 3d that is used only for this layout.
To understand better think using 2 layouts, so the scenes becomes 3: **stage**, **layout0** and **layout1**.
The **layout0** contains the base spline, the 3d stuff for the start of the stage, the 3d for the end of the stage.
The **layout1** contains the spline reversed, to make the stage counterwise, and the 3d for the start and the end are inverted.
If you have some crossroad and you want create another layout that changes the roadpath, you can also add in the layout some barrels to avoid to take the wrong way.

### gStageEditor

Now we install **gStageEditor** package: download from the [[Prerequisites|Track#prerequisites]] section at the top of this page.

After from Unity3d go to <kbd>Assets</kbd> -><kbd>Import Package</kbd> -><kbd>Custom Package..</kbd> and choose the file downloaded:

![](img/stage_Unity_2016-07-24_10-21-02.png)

Make sure to have all the items checked (1) and click **Import**.

now you have a new folder called **gStageEditor** into your Assets folder:

![](img/stage_Unity_2016-07-24_10-23-15.png)

### Layouts

Now let's work with the layout section, this is a very interesting step:
We create an empty gameobject called like the scene (**layout0**), position it at 0,0,0 and add the component **Layout Path**:

![](img/stage_2016-07-24_10-47-00.gif)

Now import the spline xml clicking the **Import XML** button:

![](img/stage_Unity_2016-07-24_10-51-24.png)

and if everything is ok you can see a green line at the middle of the road.. this is the spline of the layout!!

#### Adding start/finish points

The next step is to set the start and the finish of the stage: to do this, click the **layout0** gameobject and add the component **Start Finish**:

![](img/stage_2016-07-24_10-54-13.gif)

Now you can see in the scene some colored squared points:

![](img/stage_Unity_2016-07-24_10-55-50.png)

If you change the settings of the **Start Finish** component, you can see the points of the scene that move...

[![](https://img.youtube.com/vi/Ul47y6tfj7E/0.jpg)](https://www.youtube.com/watch?v=Ul47y6tfj7E)

In this video I modified the start, the end, i've calculated the split points and placed the signboard of this layout.
