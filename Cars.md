#:warning: **This guide will change according to the development**


### Prerequisites
To start creating a car you need as following:

* Unity3d *(currently we use Unity 2017.4 LTS)* 
  You can download it from here [link to the installer](https://download.unity3d.com/download_unity/645c9050ba4d/UnityDownloadAssistant-2017.4.4f1.exe?_ga=2.242648578.1284376356.1527619052-297794404.1510949832)
  
* gCarEditor *(our asset for unity3d)* https://github.com/gRally/gCarEditor/releases
  This is our asset with tools to define the car _(physics, 3d stuff)_
  You have just to download the last one with the higher version number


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

Before adding the gRally tools I suggest you to set some project settings in order to have the best match in terms of visual preview with the game.
This step is ** strongly recommended** but not necessary.

Go to Unity menu Edit-> Project Settings
![](img/gStageEditor/projectSettings.jpg)
<br>Select "Player" and scroll to "other settings". 
![](img/gStageEditor/gamma.jpg)
<br>Change Color Space to "Linear".

Then, again from the Project Settings, go to "Quality"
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

Ok. Now you are ready to add gCarEditor
