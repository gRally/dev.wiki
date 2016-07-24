:warning: **This guide is still under construction, also because the physics part for the track is to rewrite to have a better management of the various surfaces in the stage.**

### Prerequisites
To start creating a track you need these things:
* 3d studio max or similar
* Unity3d *(currently we use Unity 5.4 that is still in beta)* http://unity3d.com/unity/beta
* gTrackEditor *(a package for unity3d)* https://github.com/gRally/dev/blob/master/gTrackEditor_2016_05_31.unitypackage
* this script for 3d studio to export a spline for the road https://gist.github.com/ghiboz/005d72b6eec3a75bc000

### Unity3d
Here is a short explanation for the Unity3d development environment.

Launch Unity3d and select a new project:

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

Now I suggest to create some folder useful to order the things into the project:

![](img/stage_Unity_2016-07-24_09-49-55.png)

And the last operation is save the scene with the **main** name.
 * press (<kbd>CTRL</kbd>+<kbd>S</kbd>) and save the scene under *Scenes* folder.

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
The **layout1** contains the spline reversed, to make the stage contrairwise, and the 3d for the start and the end are inverted.
If you have some crossroad and you want create another layout that changes the roadpath, you can also add in the layout some barrels to avoid to take the wrong way.

### gTrackEditor

Now we install **gTrackEditor** package: download from the [[Prerequisites|Track#prerequisites]] section at the top of this page.

After from Unity3d go to <kbd>Assets</kbd> -><kbd>Import Package</kbd> -><kbd>Custom Package..</kbd> and choose the file downloaded:

![](img/stage_Unity_2016-07-24_10-21-02.png)

Make sure to have all the items checked (1) and click **Import**.

now you have a new folder called **gTrackEditor** into your Assets folder:

![](img/stage_Unity_2016-07-24_10-23-15.png)

### Import

We have created a very simple scene to test this method to work with Unity3d.. The scene in 3d studio is here: **[track_piece_3dsmax2010.zip](bin/track_piece_3dsmax2010.zip)**. Here you can find a fbx scene exported and the spline xml: **[track_piece.zip](bin/track_piece.zip)** and here the textures:  **[track_piece_textures.zip](bin/track_piece_textures.zip)**

Now, extract all the files into a temporary folder and drag&drop into the Fbx and textures previously created:

![](img/stages_2016-07-24_10-32-16.gif)

Now we can import the mesh into the scene: simply drag the fbx from the project to the **stage scene**:

![](img/stage_2016-07-24_10-36-18.gif)

Now we have the stage imported!! next step is to manage the materials:

#### materials
Unity3d uses great shaders to manage the materials (http://blogs.unity3d.com/2015/02/18/working-with-physically-based-shading-a-practical-approach/).

I've created some simple shaders to use.. in this stage we have only a diffuse texture, so we use the shader **grsD**.

Select the *erba* submesh and change like this:

![](img/stage_2016-07-24_10-40-40.gif)

Make the same thing for the road mesh/material and we have our stage materialized!

![](img/stage_Unity_2016-07-24_10-42-42.png)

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
