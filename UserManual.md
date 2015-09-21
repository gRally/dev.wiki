> This manual must be updated periodically, after changes and enhancements to  **gRally**: If you find errors or missing, please notice [here](https://github.com/gRally/dev/issues).

# Menu Manual
The first approach to gRally after the installation is the **Menu** *(gRally.exe)*.

> :warning: At the moment this program is extremely temporary, will not be updated except for criticals bug 'cause the next-gen Menu is on the way.

Below are shown the main configs, to modify some other settings, you need to modify manually these settings. *(this is due to a work in progress situation... :innocent:)*.. the setting are stored into three different files under `..\Documents\gRally` folder

> :warning: Make sure to made the changes on these files without the gRally Launcer opened, otherwise gRally launcher overwrite the file.


 * **[[gRally.ini|ConfigGrally]]**: the main settings file.
 * **[[render.ini|ConfigRender]]**: the graphics settings.
 * **[[controls.ini|ConfigControls]]**: the controls settings.

Here are the main sections of the menu:

![sections](img/sections.png)

## 1. Login.
![login](img/login.png)

Here you need to insert the username/password from the [gRally forum](http://forum.grally.net) to let gRally to upload the hotlaps.

## 2. Drive.
![drive](img/drive.png)

Here is the main page of the **Menu**.
In this page you can choose what do you want to do:

### 2.1 Car selection.
With this combobox you can choose your car *(at the moment only the 131...)*.

### 2.2 Setup.
![setup](img/setup.png)

Here you can create/save/load setups to use ingame. at the moment only few settings are editable, due that the car is old and also the real car doesn't have too much settings available.

### 2.3 Paint.
![paint](img/paint.png)

Here you can customize the look of the car. You have 2 different types of car paint: Patterns and liveries:

Patterns: to paint the car you need to choose a proper pattern and a maximum number of 4 colors *(this depends to the pattern.. usually the first pattern uses only one color for all the car chassis)* to customize the livery.

Liveries: opening this window, you can choose which livery use: the liveries file must be placed into `..\Documents\gRally\Cars\131\Livery`.

### 2.4 Track selection.
With this combobox you can choose your track to drive in.

The track name contains the folder of the track *(with the version after the - sign)* and the layout inside the parenthesis.

### 2.5 Drive.
Clicking this button you're ready to drive!

### 2.6 Replay selection.
With this combobox you can choose which replay play.

:warning: due the temporary menu, if you save a replay, you need to close the **Menu** and reopen.. sorry for the apology.

### 2.7 Replay.
Clicking this button you're ready to watch the replay selected as wrote before.

### 2.8 New Recce.
The pacenotes are extremely in development, and with this feature, you can create your own pacenotes doing a recce:
To do this you need:

 1. drive along the stage as slow as you reach to do all the turns without steering correction and trying to do your perfect line.
 2. save the replay of this drive.
 3. select this replay and press the 'New Recce' button.
 4. you can see the recce and at the end you're enabled to save your own pacenotes.

## 3. Controls configuration.
![controls](img/controls.png)

In this page you need to configure your control system.

:warning: If you use an analogic device *(you've checked the Use Analogic Device checkbox)*, you need to configure everything, otherwise **gRallySim** crash.

If you doesn't use Analogic Device, means that you use keyboard:

 * **`S`** Accelerate.
 * **`X`** Brake.
 * **`Q`** Gear UP.
 * **`SPACE`** Gear DOWN.
 * **`Z`** HandBrake.
 * **`,`** Turn left.
 * **`.`** Turn right.
 * **`E`** Start Engine *(if you use manual clutch, the car engine needs to be started)**.
 * **`L`** Turn Lights on/off.
 * **`K`** Save screenshot in the `..\Documents\gRally\screenshots` folder.

## 4. Config.
This section is not working yet.

## 5. Video Settings.
![videosettings](img/videosettings.png)

This page is useful to configure the basic graphics settings.

# Ingame Manual
