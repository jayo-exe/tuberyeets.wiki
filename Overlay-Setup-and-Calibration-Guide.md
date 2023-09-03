## Setting up the TuberYeets Overlay 

The TuberYeets Overlay is what we use to visually display thrown objects and play sounds in OBS.  This is accomplished through a Browser Source.  Once you've properly enabled the VTube Studio connection in TuberYeets, enable the Overlay connection. The status for this connection should show should be **waiting** as it waits to get a signal from the Overlay. 

!["waiting" status seen on the Settings screen](https://github.com/jayo-exe/tuberyeets/assets/112520757/68a017f0-a788-400f-90ec-e9ac82edd6fd)

If you visit the "Overlay -> Setup" Tab, you'll be provided with the URL of the overlay file to add as a browser source in OBS: 

![Browser Source URL is copied from the Overlay Setup tab](https://github.com/jayo-exe/tuberyeets/assets/112520757/2dfc331f-db00-4cfc-90b6-27abf1eaf36e)

Open OBS and add a new Browser Source using the URL Provided.  It is important that you do not check the "Local File" box (even though this file exists on your machine).  You should also set this source to the **same dimensions as your VTube Studio Window**.  This will be explained in the "Calibrating the Overlay" section below.  Here's an example of what a proper setup for this Browser Source might look like in OBS: ![Browser Source settings screen](https://github.com/jayo-exe/tuberyeets/assets/112520757/a62f704a-c44c-4721-b329-b5362b9e7f6f)

Once the browser source has been added and is running, the status indicator for the Overlay Connection will change to **wait-for-vts**. you'll see _another_ Authorization Request in VTube Studio, this time for the TuberYeets Overlay.  The overlay uses this separate API Connection to VTube Studio to get information about the model's current position (which allows accurate object placement, even as you move around the screen), as well as to move the model and apply "physics" when being impacted by thrown objects.

![VTube Studio Authorization Request for the Overlay](https://github.com/jayo-exe/tuberyeets/assets/112520757/88aada4e-6bb5-4e64-953f-3c5c56fb692f)


Once the Browser Source has been added and authorized, the Status indicator on the Overlay connection should say **connected**:  

!["connected" status seen on the Settings screen](https://github.com/jayo-exe/tuberyeets/assets/112520757/3fbbc1d1-4b83-4686-9f06-77c0d0f042fe)

## Calibrating the Overlay

If this is your first time setting up TuberYeets, you'll want to calibrate the overlay so objects are thrown properly.

Rather than specifying a place on-screen to throw objects, TuberYeets actively tracks your model's position on the VTube Studio screen space, allowing it to accurately throw objects even when your model moves around the screen.  It is for this reason that the Overlay should be set to the **same resolution as your VTube Studio window**, and placed directly overtop of the relevant source in OBS.  This way, TuberYeets cam determine the model's position on the VTube Studio stage and throw objects to the exact same position within the overlay.  If this is set up properly, this means TuberYeets will always throw objects at the right place.

When both the Overlay and VTube Studio connection status are **connected**,  "Overlay -> Setup" tab (you may need to go to another tab and come back if you were already on this tab).  It should look like this: 

![Idle Calibraion Screen](https://github.com/jayo-exe/tuberyeets/assets/112520757/9f069a21-264b-4d23-8628-f44e8cc61588)

It is important to note that we are _not setting a fixed point on the screen_ at which to throw things.  This process is going to determine where items should be thrown **relative to the position of your model**.  Your model will resize during this process, and you will be asked to move it to another place on-screen.  **Don't worry**, you'll be moved back to your regular size/position when the process is complete.  

After Clicking "Start Calibration", check OBS.  You should notice that your model has been made very small, and there is a target/crosshair on the Overlay.  Use OBS Studio to move your model so that the crosshair lines up with the spot on your model where thrown objects should be aimed. Alternatively, you could interact with the Browser Source to move the crosshair on top of your model  **It is IMPORTANT that you do not resize your model during this step**: 

![Calibration Step 1](https://github.com/jayo-exe/tuberyeets/assets/112520757/82ec7949-99cb-478d-a1be-ed51862cffcd)


Once you're satisfied with the position of the crosshair on your model, go back to the TuberYeets App and click "Continue Calibration".  This time, you're model will be scaled up to maximum size.  Again, the goal is to align the crosshair with the part of your model that should be targeted.  Again, do not resize your model during this step, just use VTube Studio to move it into the correct position:

![Calibration Step 2](https://github.com/jayo-exe/tuberyeets/assets/112520757/b10dd0f0-ee56-493a-8134-8e6621de4fe8)


Once you're also satisfied with this target position, go back to TuberYeets once again, and click "Confirm Calibration".  Your model will be re-scaled back to normal and moved back into the position it was in before calibration started.  The calibration screen should now look exactly as it did before, stating the calibration is complete!

Congratulations!  Tuberyeets is now calibrated and ready for use!
