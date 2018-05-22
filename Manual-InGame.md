# Ingame Manual
![ingame](img/ingame_incar.jpg)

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

## Start procedure:
When you start driving the countdown start to decrease: you have **30 seconds** to reach the starting line _(there's the banner across the road and the rally sign to indicate it)_:
To avoid false start the **latest 3 seconds** before the start the countdown become purple, and you should stay locked to avoid 30 seconds of penalty;

## F1: Tyre
![tyre](img/F1_tyre_3.jpg)

If you press **`F1`** button, in the bottom right corner appears the tyre info panel.
Looking to the sample image, the info shown are:
1. the tyre type
2. the cyan/bright blu is the graphic overview about tyres temperatures. There is the internal and external tyre temperatures
3. Grip level
4. Which surface the tyre is touching
5. First numbers row is external - internal temperatures *(in °celsius)*
   Second row is surface ID and the pressure *(in [bars](https://en.wikipedia.org/wiki/Bar_(unit)))* 

## F2: Graphics Settings
![sky](img/F2_graphics_settings_2.jpg)

If you press **`F2`** button, in the middle of the screen appears the sky info: here you can modify some settings like the time of the day, the clouds coverage, and the graphic effects.

## F3: Feedback
![ff](img/F3_feedback_2.jpg)

If you press **`F3`** button, in the bottom right corner appears the force feedback info panel. Here you can edit the force feedback settings and save them to the *controls.ini*.

## F4: Monitor

### Single monitor or triple monitor with single render:
![monitor](img/F4_monitor.jpg)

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

### Telemetry:
![monitor](img/F5_telemetry.jpg)

### FPS stats:
![monitor](img/F6_fps_stats.jpg)

The main value you have to check is the first, the green one.
The others are shown to help you when you report strange problem with FPS.