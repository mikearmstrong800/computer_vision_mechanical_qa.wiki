NOTE:  As of 11/20/25 CVQA has been in clinical use for over five years.  Currently, we're working on CVQA2 which is still in development.  We will update this wiki with a link to the new system when testing is complete and it's ready for clinical deployment.


# **Computer Vision Mechanical QA (CVQA) Wiki**

Computer Vision Mechanical QA is a system for rapidly performing monthly mechanical quality assurance on medical linear accelerators.
Tests can be completed in about twelve minutes - five minutes to set up the system and seven minutes to do the tests.  Below you will find helpful information to build, commission and use your own system.  The system is designed for a TrueBeam.

## **Building the System**

A materials list is included in the CVQA System/Materials folder, and Fusion, STEP and STL files are in the CVQA System/Camera Mount Hardware folder.  An STL of the entire camera mount is included in the CVQA System/Camera Mount Hardware folder so you can see what it's supposed to look like.  You'll need to 3D print the handle/camera mount (back_support_camera_mount-V2.STL).  The material isn't critical but we use PLA.  Four heat-set inserts need to be installed on the handle to attach the aluminum extrusions for the Varian MLC Port Film Graticule tray.  The aluminum extrusions that hold the Varian tray to the handle need to be fabricated from the CAD files. The shroud fits over the camera to help keep the lens from being accidentally adjusted.  The cap fits over the shroud to protect the lens and could be printed from flexible filament.

We purchased the standard 300x200 ChArUco calibration board from Calib.io (https://calib.io/products/charuco-targets?variant=9400454807599)

We ordered the custom CVQA ArUco marker board from Calib.io as a custom order.  The PDF we sent them is in the CVQA System/ArUco Marker Board folder.

Note that the included treatment plan for CVQA assumes the marker board is 1cm thick.  You'll need to modify the plan for your board if you choose to have one fabricated from a print shop or other source.  We had two boards printed and mounted by a local print shop before switching to Calib.io because the accuracy was not desirable.

## **Camera Calibration**

These instructions assume you are using a Teledyne Flir Blackfly BFS-PGE-50S5M-C camera with an Edmund Optics 58-000 8.5 mm lens.

Before using CVQA, the camera must be set up and calibrated.  The calibration utility uses the included ChArUco 9x14 calibration board.  A treatment plan for a Varian TrueBeam is used to move axes to the various camera poses.

### **Camera Setup**

It's best to set up the camera in the normal QA environment.  The system should work over a fairly reasonable range of room brightness, but we recommend the treatment room being fairly dark.  For example, we turn all room lights off and only have a light over the sink on.  Turn on the field light and set the jaws to 40x40.  Align the board to the crosshairs.  With the field light on, set the aperture to nearly fully closed.  The narrow aperture gives a deep depth of field so you should be able to get both near and far markers into focus. Adjust focus until the near and far ArUco markers are all in focus.
 
### **Camera Calibration**

Use the 9x14 ChArUco board from this repository for calibrations.  There is no configuration in the calibration utility for any other board.

Load the supplied TrueBeam camera calibration plan.  Click the "Start Live" button at the top right to start video.  Advance through the treatment plan and click "Acquire Image" for each position.  There are twenty in the plan.  When all twenty images have been acquired, click "Calibrate" and then "Save Calibration".  You can optionally click ">" to Verify the images.  During verification, each image will be displayed, first the raw, followed by the corrected image.  The corrected image is labeled with the RMS error.  This value is typically in the 1mm range.

The calibration file, cvqa_config.xml was saved to CVQA Camera Calibration\config.

To load and calibrate an existing image set of the specified ChArUco board, you can right click on the Acquire Image button and point the dialog to the location of the image files.

Camera calibration is based on the pinhole camera model.  There is much information online on the topic.  Here's information on OpenCV ChArUco calibration: https://docs.opencv.org/4.x/da/d13/tutorial_aruco_calibration.html

### **Fine Tuning the Camera Calibaraion Results**

We have found that the camera matrix produced by the above calibration process needs to be refined (or tuned) to optimize the results of the vertical offset measurements.  This is done by (ADD DESCRIPTION) (comment from reviewer: "Maybe include quantify the tuning process (iterations, convergence criteria). Discuss whether this tuning is site-specific or transferable. Consider moving this to a limitations subsection.")




