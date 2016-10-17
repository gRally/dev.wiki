> This manual will be updated periodically, after changes and enhancements to  **gRally**: If you find errors or missing information, please let us know it [here](https://github.com/gRally/dev/issues).

# Menu Manual
After the installation of the software, by clicking on the **gRally** icon you will see the game launcher **Menu** *(gRally.exe)*.

> :warning: Right now, the GUI is coming from a very early stage and a new one is currently under development. Bugs or issues, if not critical, will not be fixed.

The GUI allow to configure the main aspects of the game while others have to be adjusted manually. *(this is due to a work in progress situation... :innocent:)*. The settings are stored into three different files under `..\Documents\gRally` folder

> :warning: In case you have to edit these files, be sure to do it with the launcher closed, otherwise, otherwise gRally launcher will overwrite the file you've just edited.


 * **[[gRally.ini|ConfigGrally]]**: this file contains the main settings of the game.
 * **[[render.ini|ConfigRender]]**: this file contains the graphical settings.
 * **[[controls.ini|ConfigControls]]**: this file contains the controls settings.

The GUI offers the possibility to access different sections:

![sections](img/sections.png)

## 1. Login.
![login](img/login.png)

This is the section where you have to insert the username/password you use in the [gRally forum](http://forum.grally.net). By doing this, you will enable gRally to upload your times on the server and in the near future to apply automatically to the doors your racing number.

## 2. Drive.
![drive](img/drive.png)

This is the main page of the **Menu**.
In this page you can choose:

### 2.1 Car selection.
Thanks to this combobox, you can choose your car *(for the time being only the 131 is available...)*.

### 2.2 Setup.
![setup](img/setup.png)

Here you can create/save/load setups to use ingame. Right now, only few settings are editable: this is not a bug! Remember that you're driving an old car that doesn't offer the possibility to adjust many settings.

### 2.3 Paint.
![paint](img/paint.png)

Here you can customize the look of the car. You can do it in two way: one is using patterns, the other is to use original liveries.

Patterns: use them if you want to paint the car in an original way. Choose one pattern from the available selection and start playing with a maximum number of four colors *(this number may vary according to the pattern design. Usually the first pattern uses only one color for all the car chassis)* to customize the livery.

Liveries: use them if you want to race with one historical and original livery. You can of course also create your own livery (keeping in mind that the numberplate and the window stickers will be automatically added by the software and cannot be modified), saving the file into `..\Documents\gRally\Cars\131\Livery`. You can use the forum the [gRally forum](http://forum.grally.net) to get more information.

### 2.4 Track selection.
With this combobox you can choose the special stage you want to drive in.

The special stage/track name visible in the combo is made with composed by the folder of the track *(with the version after the - sign)* and the layout inside the parenthesis (this is very helpful in the case of the testing ground tracks).

### 2.5 Drive.
Clicking this button you're ready to drive!

### 2.6 Replay selection.
With this combobox you can choose the replay to watch.

:warning: Since the GUI version we're using is old, when you save a replay you will not be able to find it inside the combobox. To see it, you need to close the **Menu** and open again the launcher.

### 2.7 Replay.
Clicking this button you're ready to watch the replay selected as wrote before.

### 2.8 New Recce.
This feature allows the driver to create your own pacenotes during the recce of a special stage. The pacenotes is a feature that is currently in development, please keep it in mind!
To make it work properly, you need to follow these steps:

 1. drive along the stage very slowly. You should be able to go through the different corners without any steering correction, trying to do your perfect line.
 2. save the replay of this drive.
 3. select this replay and press the 'New Recce' button.
 4. you can see the recce and at the end you will be able to save your own pacenotes.

## 3. Controls configuration.
![controls](img/controls.png)

In this page you can configure your device.

:warning: If you use an analogic device *(you've checked the Use Analogic Device checkbox)*, you need to configure everything, otherwise will **gRallySim** crash.

If you don't use an analogic device, means that you use a keyboard. These are the keys to use in case you want to play:

 * **`S`** Accelerate.
 * **`X`** Brake.
 * **`Q`** Gear UP.
 * **`SPACE`** Gear DOWN.
 * **`Z`** HandBrake.
 * **`,`** Turn left.
 * **`.`** Turn right.
 * **`E`** Start Engine *(if you use the manual clutch, the car engine needs to be started)**.
 * **`L`** Turn Lights on/off.
 * **`K`** Save a screenshot in the `..\Documents\gRally\screenshots` folder.

## 4. Config.
This section is not working yet.

## 5. Video Settings.
![videosettings](img/videosettings.png)

In this page you can configure the basic graphics settings.