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

# Ingame Manual
![ingame](img/ingame.png)

After pressing the "Drive" button (see 2.5) and after the loading screen, you will find yourself at the wheel of the car. From your seat, you will see some panels:

 1. Odometer: here show the traveled distance.
 2. Online: here is shown the online situation:
  * Connect icon: RED, if you're not connected (or because you haven't logged in or in case of an internet connection problem).
  * Login: GREEN if your credentials are ok!
  * 1: GREEN when you reach the split 1 and the time is sent to the server.
  * 2: GREEN when you reach the split 2 and the time is sent to the server.
  * 3: GREEN when you reach the split 3 and the time is sent to the server.
  * Flag: GREEN when you reach the end of the stage and the time is sent to the server.
 3. Timer: you have 30 seconds to reach the start line and wait for the countdown. After the start, it shows the current stage time.
 4. Info: display see info such as speed, rpm, gear and the bar for the three pedals pressure and the handbrake.

You can move these panels wherever simply dragging&dropping them with the mouse.

:warning: When you will be at the wheel of your car, at the beginning of the stage, your car will be blocked with the handbrake. Indeed, the purple bar *(handbrake)* is showing it. To start driving you need to unblock the handbrake (pressing the button or acting on the device you've setted as handbrake).

## F1: Tyre
![tyre](img/f1_tyre.png)

If you press **`F1`** button, in the bottom right corner appears the tyre info panel: for the time being, it is showing the pressure for each tyre *(in [bars](https://en.wikipedia.org/wiki/Bar_(unit)))* and the temperature *(in °celsius)*.

## F2: Graphics Settings
![sky](img/f2_graphics_settings.png)

If you press **`F2`** button, in the middle of the screen appears the sky info: here you can modify some settings like the time of the day, the clouds level, the fog, etc...

## F3: Feedback
![ff](img/f3_feedback.png)

If you press **`F3`** button, in the bottom right corner appears the force feedback info panel. Here you can edit the force feedback settings and save them to the *controls.ini*.

## F4: Monitor

### Single monitor or triple monitor with single render:
![monitor](img/f4_single_monitor.png)

Here you can change the fov and save it.

:warning: thanks to [@DjFIL007](https://github.com/DjFIL007): for the users that have triple monitor but single render:
 > if using trimonitor the FOV needs to be set to your hFOV x 3... for me this is 144 (3 x 48). https://github.com/gRally/dev/issues/256#issuecomment-144119753

### Triple monitor with separate render:
![monitor](img/f4_triple_monitor.png)

Here you can change the trimonitor settings:
 * **distance**: the distance between your POV and the center monitor, in mm.
 * **width**: the width of the monitor viewable area, in mm.
 * **bezel**: the width of the borders *(distance between the center and the lateral monitor)*, in mm.
 * **angle**: the angle between the center and the lateral monitor, in degree.
