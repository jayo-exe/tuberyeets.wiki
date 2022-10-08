## Authorizing the TuberYeets BRIDGE Application
The main TuberYeets Application is called the BRIDGE, because it servers as a bridge between the TuberYeets Overlay, the VTube Studio API, and Crowd Control. Whenever you start TuberYeets, VTube studio will ask you to approve the connection to the TuberYeets API:
![TuberYeets BRIDGE Auth](https://i.gyazo.com/0022b92fc80a9d57b79128749560fd88.png)

The TuberYeets BRIDGE uses this API Connection to gather information such as a list of Hotkeys and Expressions (so you can select these when setting up your Crowd Control triggers).  When handing an action from Crowd Control this API connection will also be used to activate and decativate Hotkeys and Expressions on your model.

At this time, TuberYeets does not save a copy of the authorization received from VTube Studio.  This means that every time the application starts, you'll need to authorize it within VTube Studio.

## Setting up the TuberYeets BONKER Overlay
The TuberYeets BONKER Overlay is what we use to visually display thrown objects and play sounds in OBS.  This is accomplished through a Browser Source.  Once you've set up the BRIDGE as described above, the status bar on the bottom of the window should read "Connecting to Browser Source".  If you visit the "Calibrate" Tab, you'll be provided with the URL of the overlay file to add as a browser source in OBS: ![Browser Source URL is displayed in the Calibrate tab](https://i.gyazo.com/0640a0655d75fea1338d787af058ff2c.png)

Open OBS and add a new Browser Source using the URL Provided.  It is important that you do not check the "Local File" box (even though this file exists on your machine).  You should also set this source to the **same dimensions as your VTube Studio Window**.  This will be explained in the "Calibrating the Overlay" section below.  Here's an example of what a proper setup for this Browser Source might look like in OBS: ![Browser Source settings screen](https://i.gyazo.com/089583d58bcbefc23d335da63bdc26fb.png)

Once the browser source has been added, you'll see another Authorization Request for the TuberYeets BONKER Overlay.  The overlay uses this separate API Connection to get information about the model's current position (which allows accurate object placement, even as you move around the screen), as well as to move the model and apply "physics" when being impacted by thrown objects. Like the BRIDGE, you'll need to authorize this API Connection every time you start OBS or refresh the overlay.

Once the Browser Source has been added and authorized, the Status indicator on the TuberYeets app should say "Ready".  If this is your first time setting up TuberYeets, you'll want to calibrate the overlay so objects are thrown properly.

## Calibrating the BONKER Overlay

Rather than specifying a place on-screen to throw objects, TuberYeets actively tracks your model's position on the VTube Studio screen space, allowing it to accurately throw objects even when your model moves around the screen.  It is for this reason that the Overlay should be set to the **same resolution as your VTube Studio window**, and placed directly overtop of the relevant source in OBS.  This way, TuberYeets cam determine the model's position on the VTube Studio stage and throw objects to the exact same position within the overlay.  If this is set up properly, this means TuberYeets will always throw objects at the right place.

Once the app is in the "Ready" State, go to the "Calibrate" tab (you may need to go to another tab and come back if you were already on this tab).  It should look like this: ![Idle Calibraion Screen](https://i.gyazo.com/02c637ee460b6c3aba2430e4505b160b.png)

It is important to not that we are not setting a fixed point on the screen at which to throw things.  This process is going to determine where items should be thrown **relative to the position of your model**.  Your model will resize during this process, and you will be asked to move it to another place on-screen.  **Don't worry**, you'll ber moved back to your regular size/position when the process is complete.  

After Clicking "Start Calibration", check OBS.  You should notice that your model has been made very small, and there is a target/crosshair on the Overlay.  Use OBS Studio to move your model so that the crosshair lines up with the spot on your model where thrown objects should be aimed. Alternatively, you could interact with the Browser Source to move the crosshair on top of your model  **It is IMPORTANT that you do not resize your model during this step**: ![Calibration Step 1](https://i.gyazo.com/d05b1f842904d2b7610207dec43f0f74.png)

Once you're satisfied with the position of the crosshair on your model, go back to the TuberYeets App and click "Continue Calibration".  This time, you're model will be scaled up to maximum size.  Again, the goal is to align the crosshair with the part of your model that should be targeted.  Again, do not resize your model during this step, just use VTube Studio to move it into the correct position: ![Calibration Step 2](https://i.gyazo.com/124e06207dcfce732568f7ef73d7dedb.png)

Once you're also satisfied with this target position, go back to TuberYeets once again, and click "Confirm Calibration".  Your model will be re-scaled back to normal and moved back into the position it was in before calibration started.  The calibration screen should now look like this: ![TuberYeets Calibration Complete](https://i.gyazo.com/939d642e8e46d664a2ec10afcbe088f2.png)

Congratulations!  Tuberyeets is now calibrated and ready for use!
