## Setting up the TuberYeets Overlay
The TuberYeets Overlay is what we use to visually display thrown objects and play sounds in OBS.  This is accomplished through a Browser Source.  Once you've properly enabled the VTube Studio connection in TuberYeets, enable the Overlay connection. The status for this connection should show should be **connecting** as it waits to get a signal from the Overlay.  

If you visit the "Overlay -> Setup" Tab, you'll be provided with the URL of the overlay file to add as a browser source in OBS: ![Browser Source URL is displayed in the Overlay Setup tab](https://i.gyazo.com/0640a0655d75fea1338d787af058ff2c.png)

Open OBS and add a new Browser Source using the URL Provided.  It is important that you do not check the "Local File" box (even though this file exists on your machine).  You should also set this source to the **same dimensions as your VTube Studio Window**.  This will be explained in the "Calibrating the Overlay" section below.  Here's an example of what a proper setup for this Browser Source might look like in OBS: ![Browser Source settings screen](https://i.gyazo.com/089583d58bcbefc23d335da63bdc26fb.png)

Once the browser source has been added and is running, the status indicator for the Overlay Connection will change to **wait-for-vts**. you'll see _another_ Authorization Request in VTube Studio, this time for the TuberYeets Overlay.  The overlay uses this separate API Connection to VTube Studio to get information about the model's current position (which allows accurate object placement, even as you move around the screen), as well as to move the model and apply "physics" when being impacted by thrown objects.

Once the Browser Source has been added and authorized, the Status indicator on the Overlay connection should say **connected**.  If this is your first time setting up TuberYeets, you'll want to calibrate the overlay so objects are thrown properly.

## Calibrating the Overlay

Rather than specifying a place on-screen to throw objects, TuberYeets actively tracks your model's position on the VTube Studio screen space, allowing it to accurately throw objects even when your model moves around the screen.  It is for this reason that the Overlay should be set to the **same resolution as your VTube Studio window**, and placed directly overtop of the relevant source in OBS.  This way, TuberYeets cam determine the model's position on the VTube Studio stage and throw objects to the exact same position within the overlay.  If this is set up properly, this means TuberYeets will always throw objects at the right place.

When both the Overlay and VTube Studio connection status are **connected**,  "Overlay -> Setup" tab (you may need to go to another tab and come back if you were already on this tab).  It should look like this: ![Idle Calibraion Screen](https://i.gyazo.com/02c637ee460b6c3aba2430e4505b160b.png)

It is important to not that we are not setting a fixed point on the screen at which to throw things.  This process is going to determine where items should be thrown **relative to the position of your model**.  Your model will resize during this process, and you will be asked to move it to another place on-screen.  **Don't worry**, you'll be moved back to your regular size/position when the process is complete.  

After Clicking "Start Calibration", check OBS.  You should notice that your model has been made very small, and there is a target/crosshair on the Overlay.  Use OBS Studio to move your model so that the crosshair lines up with the spot on your model where thrown objects should be aimed. Alternatively, you could interact with the Browser Source to move the crosshair on top of your model  **It is IMPORTANT that you do not resize your model during this step**: ![Calibration Step 1](https://i.gyazo.com/d05b1f842904d2b7610207dec43f0f74.png)

Once you're satisfied with the position of the crosshair on your model, go back to the TuberYeets App and click "Continue Calibration".  This time, you're model will be scaled up to maximum size.  Again, the goal is to align the crosshair with the part of your model that should be targeted.  Again, do not resize your model during this step, just use VTube Studio to move it into the correct position: ![Calibration Step 2](https://i.gyazo.com/124e06207dcfce732568f7ef73d7dedb.png)

Once you're also satisfied with this target position, go back to TuberYeets once again, and click "Confirm Calibration".  Your model will be re-scaled back to normal and moved back into the position it was in before calibration started.  The calibration screen should now look like this: ![TuberYeets Calibration Complete](https://i.gyazo.com/939d642e8e46d664a2ec10afcbe088f2.png)

Congratulations!  Tuberyeets is now calibrated and ready for use!
