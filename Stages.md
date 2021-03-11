:warning: **As the development is not finished, something could be different. Contact us in our Discord server, we'll be more than happy to help you. You find us at this link [https://discord.gg/c7dbDn2](https://discord.gg/c7dbDn2)**


### Prerequisites
To start creating a stage you need as following:
* Blender 2.92 or 3dsmax starting from 2012 version 

* Unity3d *(currently we use Unity 2019.4 LTS)* 
  You can download it from Unity website. Follow the "Get Started" button and download the personal edition (it's free)
  
* gStageEditor *(our asset for unity3d)* https://github.com/gRally/gStageEditor/releases
  This is our asset with tools to define the stage (physical material, split times, general information about the stage, create and manage the replay cameras)
  You have just to download the last one with the higher version number

* this script for 3d studio to export a spline for the road https://gist.github.com/ghiboz/005d72b6eec3a75bc000 .
* this script for Blender to export a spline for the road https://gist.github.com/ghiboz/8b2f7193c4f0b970ae98d84ffac0fc2f . 

  It's useful to define the layout that is used by Grally to check starting line, splits time and so on.


### Unity3d
We will not explain how to use Unity3d. We recommend to learn the interface and the basic operations using the official learning resources. You'll find here [https://unity3d.com/learn/tutorials](https://unity3d.com/learn/tutorials)

It's strongly recommended to take a look at the ["interface&essentials"](https://unity3d.com/learn/tutorials/topics/interface-essentials) video section.

Now just a quick tour about Unity3d environment.

Launch it and you'll see something like this
![](img/gStageEditor/unity_start2.jpg)

Click con "New" button and you'll have this
![](img/gStageEditor/unity_new2.jpg)

 1. Insert the project name
 2. Insert the folder where you like to store it;
 3. Make sure **3D** template is selected;
 5. Click **Create**;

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

Before adding the gRally tools I suggest you to set some project settings in order to have the best match in terms of visual preview with the game.

Go to Unity menu Edit-> Project Settings<br>
![](img/gStageEditor/projectSettings.jpg)
<br>Select **"Player"** and scroll to "Other Settings". <br>
![](img/gStageEditor/gamma.jpg)
<br>Change Color Space to "Linear".

Scroll down until "Configuration" and set "Api Compatibility Level" and "Allow unsafe code" as shown below <br>
![](img/gStageEditor/apiLevel_UnsafeCode.jpg)

After that, still on the Project Settings window, click on **"Quality"** 
![](img/gStageEditor/qualitySettings.jpg)
<br>In this category you can set quality levels for the different quality levels.
We suggest to start, to change the "Ultra" level as following and leave the others as they're set.

- AntiAliasing -> Disabled
- Shadow Cascades -> Two Cascades
- V-Sync Count -> Don't Sync

After this, from Project Settings select "Graphics", uncheck the "use defaults" in the "Low (Tier1)"
![](img/gStageEditor/graphicsSetting_1.jpg)
<br>From the Tier1 settings, just change "Rendering path" to "Deferred".
![](img/gStageEditor/graphicsSetting_2.jpg)

Ok. Now you are ready to add gStageEditor

### gStageEditor
The first thing to do is to install **gStageEditor** package: download from the [[Prerequisites|Stages#prerequisites]] section at the top of this page.

After from Unity3d go to <kbd>Assets</kbd> -><kbd>Import Package</kbd> -><kbd>Custom Package..</kbd> and choose the downloaded file :

![](img/Unity_2017-07-12_11-18-53.png)

Make sure to have all the items checked and click **Import**.

Now you have a new folder called **gStageEditor** into your Assets folder:<br>
![](img/gStageEditor/gStageEditor_folder.jpg)

:warning: **Please, leave the gStageEditor folder tree as you get from import or future upgrade. It'll be easier for us to help you for any problem about it.**


#### 1. Prepare the workplace
After the installation the first thing to do is to prepare the requisities to define a stage;

To do this, simply go to the `gRally` Menu:

![](img/gStageEditor/grally_menu.jpg)

Click on:
**1. Create layers**
**2. Create default stage data**
**3. Create temp, stage and layout0 scenes** <br>
About the 4th command, at the moment it's not necessary and it will be used when you'll want to add a stage layout, for example to create a reverse path or to extend/cut the stage.
When you'll complete the first layout and you're ok with everything, you can add a new layout with that command and redo all the layout configuration steps you'll doing now.

The layers you created are useful to define particular functionalities to the gameobjects set with a specific layer.
For example, if you create an object to collide with, you have to select the object, go to the Layers properties and choose "COLLISION"

The **default stage data** contains some info about the stage, like the latitude, longitude and the default surface library;

The "**Create temp, stage and layout0 scenes**" creates and populates the 3 basic scenes needed to have a working stage for **gRally**;

![](img/gStageEditor/default_scenes.jpg)

Now you have 3 scenes in the Hierarchy, you just need to add the 3d stuff into these scenes;
* **temp** scene: First thing to remember is that this scene will not be exported.
  As default, you'll find here a Main Camera, a Directiona Light and some GameObject needed to place the cameras around the stage;
* **stage** scene: This is the 'hero' scene, it must contain all the 3d things used as base for all the layouts of the stage, in other words all the elements shared by all the layouts.
  In this scene you'll place all the 3d meshes about roads, trees, objects, terrains and so on.
* **layout0** scene: The stage needs at least one layout _(you can add some other layouts from the menu)_.
  Every layout contains the path of the layout, the camera info, and all the 3d that is only needed in this specific layout, for example, the marshalls zone at the start of the stage, must be placed here, 'cause in the hypothetical layout1 _(reverse of layout0)_ the marshalls zone will be in another place.

Now you're ready to create your first stage.
To help you understanding how to export a stage, we created a FBX file with a simple stage 1km long with just two basic ground meshes: grass and road.
This file is downloadable [here](example_files/1km.zip)

Now go to your empty project.
Go to the "Assets" folder, select it, right click and select <kbd>Create</kbd>, then <kbd>Folder</kbd>.
Name it "Meshes".
Open the "1km.zip" file and extract the FBX inside the "Meshes" folder.
Your project should be something like this
![](img/gStageEditor/unity_meshes_2.jpg)


Now add the "1km" prefab you have in the "Meshes" folder inside the "stage" scene. Using drag&drop into the "stage" scene in the "scene" panel , it uses the original position of the object you're adding.
Otherwise, Unity3d will use the center of the cam view as pivot origin.

![](img/gStageEditor/unity_add_meshes2.jpg)

As you can see in the "Hierarchy" panel I have 3 gameobjects inside the "stage" scene:
- "1km" is the reference to the FBX file
- "grass001" and "road" are referring to the 2 objects inside that file.

Now you must set two different properties of these geometries to say to gRally that those geometries have physical attributes and they must be used for the simulation.
To do this you have to select the 2 gameobjects "grass001" and "road" .
Then go to the "inspector" panel and look to the top right of this panel.<br><br>
Here you have : "Static" and "Layer".<br>
Set "unchecked" for Static and where there is the property "Layer", click on the dropdown menu and select "COLLISION".
![](img/gStageEditor/set_collision.jpg)

For all the other gameobjects that are not related with the simulation, you can enable the "Static" properties.

Now you have to add two physical materials: a grass material and an asphalt one.
As you did before with geometries, you add a "Materials" folder.
Select the "Assets" folder,  right click and select <kbd>Create</kbd>, then <kbd>Folder</kbd>.
Name it "Materials".

![](img/gStageEditor/unity_create_folder.jpg)

After that, you can create there the 2 materials.
Select "Materials" folder, right click and select <kbd>Create</kbd>, then <kbd>Material</kbd>.
Name it "grass".
![](img/gStageEditor/unity_create_materials.jpg)
Now the material created has the default Unity3d standard material based on the standard shader (it's a PBR shader with a metallic workflow).
You need to change it with a gRally physical material.

With the material selected, go to the "inspector".<br>
Just below the name of the material you have a "Shader" property. 
Click on the dropdown menu and navigate to "gRally" and select "PhysRoad v2"

![](img/gStageEditor/gRally_Physroadv2.jpg)

Now the material should looks like this<br>
![](img/gStageEditor/physroadv2_mat2.jpg)

Before adding the textures, a brief explanation of the material properties:
* **Albedo (with Smoothness Map)** Put here a texture file with Albedo in the RGB channels and Smoothness in the Alpha channel.

* **Normal map** Put here the Normal map. Pay attention that the normal map is set as "normal map" in the texture file properties.
  To check this, select the normal map file, go to the "inspector" and set the "Texture type" as "Normal Map".
  
* **(R)Spec-(G)Transparency-(B)AO-(A)WetMap** Put here a texture file with these maps as single channels:
  - R channel for the Specular Map
  - G channel for Transparency
  - B channel for Ambient Occlusion
  - Alpha channel for the WetMap. Wetmap for us is a map similar to an height map where the "deepest" part of the texture starts to collect more water when it rains. Take care that the deepest pixel are bright.
  
* **Tiling Main Textures** Here you can set the UV tiling multiplier

* **Offset Main Textures** Here you can set the UV Offset

* **Tiling Multipliers for far textures** Here you can set a different UV map for far main textures reducing the tiling effect.

* **Transition distance (in meters)**  Here you can set the distance from the camera to start using the multiplied UV tiliing for far textures

* **Transition falloff**  Here you can set how strong or weak is the transition between the near main textures and the far ones.

* **Mask clip value**  Here you can set how strong is the clipping of the transparency

* **_GR_displacement** Here you can set the vertex displacement. Leave at 0. You'll be able to check the vertex displacement later using the PhysDebug gameobject.

* **Use Groove Tex** Here you can choose if you want to use a Groove map.

* **Groove map** Put here the Groove map

* **Use Puddles Texture** Here you can choose if you want to use a puddles texture map.
  For every puddles texture file you can set up to 4 different puddles textures using the 4 RGBA channels. 
  
* **Puddles Texture** Put here the puddles texture.

* **Puddles Size** Here you can set the size of the puddles textures.

* **Physical Texture** Put here the Phys texture. This texture define the type of simulated material.
  Before create your first phys texture, we suggest to create a folder where put all the phys textures to keep organized the project (it will become early really crowded :) ). 
  To do it, right click in the "Assets" folder of your Project window.<br>
  ![](img/gStageEditor/createFolder.jpg)
  
  

Now duplicate (CTRL+D) the sample we provide <br>
  ![](img/gStageEditor/phytex_sample.jpg)

  and put it inside the folder you created and change its name.<br>
![](img/gStageEditor/savePhysTextures.jpeg)

  Now, put into the phys material.<br>
![](img/gStageEditor/assignedPhysTexture.jpeg)

  **Assign the material to the geometry.** <br>To do this you can drag&drop the material over the mesh.
The Phys Texture Editor will list only assigned phys materials.<br><br><br>

  Now we want to change the sample phyx texture and assign the "grass" material properties.

  Go to the gRally menu and select as below:

  ![](img/gStageEditor/phystex_edit.jpg)

  It will be open a new window with the phys texture editor.

![](img/gStageEditor/Phys_editor_firstrun.jpg)

  The buttons are quite self-explaining, so just few words on it.
  <kbd>Prev</kbd> and <kbd>Next</kbd> is used to navigate trough the Phys materials **assigned** to the scenes objects.
  Next to <kbd>Next</kbd> button there is the number of material you're modifying and its name.
  The "opacity" controls the phys texture opacity over the Albedo.
  The dropdown  on the right is used to define which material (and its grip properties) are painted on the phys texture.

  The painting works like this:
  The image is divided by 16 columns and 16 rows.
  So we have 256 cells and every cell has a kind of coordinate (column by row number) and it could be painted with a unique grip value. In this way you can create grip variations inside the physical texture.

  In our example we want to create a grass phys texture with all the cells that share one kind of grass material grip value.
  To do this, press the <kbd>All X</kbd> and <kbd>All Y</kbd> buttons.
  Go to the dropdown menu (where you see "tarmac max grip" ) and select "grass med grip".
  Then press the <kbd>Paint</kbd> button.
  It should become like this

  ![](img/gStageEditor/grass_medgrip.jpg)

  When you are satisfied,  press <kbd>Save</kbd> button.<br>
  ![](img/gStageEditor/phys_texture_modified.jpg)


  Now the material has the green grass phys texture.

  ![](img/gStageEditor/phys_tex_assigned.jpg)

By default `gStageEditor` has some preconfigured material: you can add/edit all the material types, to have, for example, more tarmac on a tarmac stage or more gravel 
types on gravel stages: the default color/values *(shown ingame when you press <key>F1</key>)*:

|Color                                                                 |Type            | usable Grip |
|--------------------------------------------------------------------- |--------------- | ----------- |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=000&G=000&B=000)     |Tarmac max grip | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=048&G=048&B=048)     |Tarmac med grip | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=096&G=096&B=096)     |Tarmac min grip | 0.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=212&G=160&B=023)     |Gravel max grip | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=255&G=208&B=071)     |Gravel med grip | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=255&G=255&B=119)     |Gravel min grip | 0.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=111&G=078&B=055)     |Dirt max grip   | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=159&G=126&B=103)     |Dirt med grip   | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=207&G=174&B=151)     |Dirt min grip   | 0.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=000&G=159&B=000)     |Grass max grip  | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=000&G=207&B=000)     |Grass med grip  | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=000&G=255&B=000)     |Grass min grip  | 0.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=023&G=095&B=103)     |Snow max grip   | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=071&G=143&B=151)     |Snow med grip   | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=119&G=191&B=199)     |Snow min grip   | 0.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=214&G=235&B=238)     |Ice max grip    | 1.0         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=227&G=242&B=243)     |Ice med grip    | 0.5         |
|![](https://www.ghiboz.com/color.php?W=80&H=24&R=241&G=248&B=249)     |Ice min grip    | 0.0         |

Now add the other graphical textures.
The sample textures are available [here](example_files/textures.zip).
Download them and extract them inside the "textures" folder under the Assets folder.<br>
After this, drag&drop the right textures inside the material texture slots as shown below.
![](img/gStageEditor/grass_full_textures.jpg)

Ok. Now you can repeat this for the road material.
At the end it should be like this.
![](img/gStageEditor/road_mat_settings.jpg)

Good.<br>Now our "fantastic" special stage is quite complete.<br>
It remains to add the information gRally needs to understand how to drive on it. 
To do this you need to create a layout.<br>
In the "Prepare the workspace", you created, using the gRally menu, the scene layout that contains a gameobject named "layout".

Select it and go to the "inspector".
![](img/gStageEditor/layout_part1.jpg)

Insert the information requested.
* **Name**: it's the special stage name referred to this layout.
* **Description**: few words to describe your stage. It will be displayed during the stage loading phase.
* **Nation**: choose the country where stage is located.
* **Surfaces and Tags**: they will be useful when will introduce filters to find special stages. At the moment you can leave as default.
* **Save times**: uncheck it if you don't want that gRally save times (both local and remote). It's useful when you want to test your stage without creating any time record.

Next go to "layout path" section.
![](img/gStageEditor/layout_part2.jpg)

Here you have to load the path of the stage.
To create the paths you can use 3 methods:
- use a spline created in Blender or 3dsmax 
- use a path created with Sentieri Unity Asset
- use a path created with Moose's procedural rally stages tool

For this stage we used the first method.<br>Two words about the spline export both 3dsmax and Blender.<br><br>**3dsmax**
We created a straight spline 1km long and then exported in XML using the 3dsmax exporter script you downloaded in the prerequisities section.
The script is simple: select the spline, run the script.
It opens a new window, save the XML file as "layout0.xml".<br><br>**Blender**<br>Select the road mesh, go to "edit mode" and use "edge select" mode.<br>Select the edge in the middle of the road. Select the edge loops.<br>![](img/gStageEditor/blender_selectLoops.jpeg)
<br>Press SHIFT+D, then press ESC and with the edge loops still selected, press P -> Selection or look at the following image.
![](img/gStageEditor/blender_meshSeparate.jpg)<br>Blender creates a new mesh with just those edges. Now exit the edit mode, select that new object and convert it to a curve using the command below.<br>
![](img/gStageEditor/blender_convertToCurve.jpg)<br>Click again the "convert to" command and now select "mesh". Now you can go to the file menu and export it.
![](img/gStageEditor/blender_gRallyExport.jpg)<br>In the Blender File View editor, browse the folder where you want to save the xml file.

If you want to quickly test a sample layout spline, you can download it [here](example_files/layout0.zip).
Create a "LayoutPaths" folder inside "Assets" and extract the XML file inside this new folder.

Now, with the layout gameobject selected, go to the "layout path", press the <kbd>import XML</kbd> button and select the file.

When the import finish (with a simple layout it's very fast) you'll find some new marker in the 3d scene view and you'll find the spline points in the inspector.
![](img/gStageEditor/layout_imported.jpg)
The big white one is the start position.<br>

:warning: **It's really important that the white marker is over the road mesh,** if not you'll have a freeze of the sim during the loading phase.

Now you must set the start/splits time/end positions.
Scroll down to the "start/finish"  and set all the position like this.
![](img/gStageEditor/start_end_positions.jpg)
Now you have to add the signals for the different time positions.
In order to do this, you have to add a mesh collider component to the road gameobject.
Select the road gameobject, go to the "inspector", press the <kbd>Add Component</kbd> button and select "Physics->Mesh collider".

Select again the layout gameobject, scroll to the "start/finish" section and press the <kbd>Place signals</kbd>.
gStageEditor places the corrected signals mesh on the road, according to the marker positions you set before.
![](img/gStageEditor/signals_placed.jpg)
Now you're ready to export the stage to gRally.

To export it you have to go to the gRally menu and choose "Export Stage".

Browse to this Steam folder

![](img/gStageEditor/export_path.jpg)

Create a folder "WikiStage" and select it to export.
When it's done launch gRally and go to <kbd>choose stage</kbd> button

![](img/gStageEditor/choose_stage.jpg)

Scroll until you find the stage WikiStage.

![](img/gStageEditor/wikiStage.jpg)


Let's drive it now!

If you're reading at this point, you should have done all right. 
If something is not working and you're stuck, you can download the working full project from here https://www.ghiboz.com/gRally/WikiStage_1km.7z.


### Additional notes
In the gRally dropdown shader list, you'll find also a shader called "Phys v2 Blend 2 Mat".<br>
This is useful to mix two set of textures to mimic two different material blend.<br>
To make the blend happens you have first to drag&drop the textures in the correct slots and then paint the Vertex Color Alpha channel of the mesh.<br>
To do this you have two main ways:
1. Paint the mesh inside your 3d software 
2. Use a Unity asset and paint directly on the Unity3d editor.<br>


### Suggested (but not requested) Unity Assets for stage creations
We suggest to use these free assets for Vertex Painting.<br>

**Vertex Painter Pro**: a really good Vertex Paint tool (but not only) made by Jason Booth. You can find free here https://github.com/slipster216/VertexPaint .<br>
**Probuilder**: not just a vertex painter tool but a set of tools to modify geometries directly inside Unity viewport. It manages also the UVs. It's free and made by Unity (actually made by Procore, now part of Unity). You'll find it on the Unity Asset Store. 