# **Computer Vision Mechanical QA (CVQA) Wiki**

Computer Vision Mechanical QA is a system for rapidly performing monthly mechanical quality assurance on medical linear accelerators.
Tests can be completed in about twelve minutes - five minutes to set up the system and seven minutes to do the tests.  Below you will find helpful information to build, commission and use your own system.  The system is designed for a TrueBeam.

## **Camera Calibration**

Before using CVQA, the camera must be set up and calibrated.  The calibration utility uses the included ChArUco 9x14 calibration board.  A treatment plan for a Varian TrueBeam is used to move axes to the various camera poses.

### **Camera Setup**

It's best to set up the camera in the normal QA environment.  That is, with the treatment room dark.  We turn all room lights off and only have a light over the sink on.  Turn on the field light and set the jaws to 40x40.  Align the board to the crosshairs.  Remember that the accuracy of the board and alignment will largely determine the precision of measurements.  With the field light on, set the aperture to the nearly fully closed and then adjust focus until the near and far ArUco markers are all in focus.

### **Camera Calibration**

Use the 9x14 ChArUco board from this repository for calibrations.  There is no configuration in the calibration utility for any other board.

Load the supplied TrueBeam camera calibration plan.  Click the "Start Live" button at the top right to start video.  Advance through the treatment plan and click "Acquire Image" for each position.  There are twenty in the plan.  When all twenty images have been acquired, click "Calibrate" and then "Save Calibration".  You can optionally click ">" to to Verity the images.  During verification, each image will be displayed, first the raw, followed by the corrected image.  The corrected image is also labeled with the RMS error.  This value is typically in the 1mm range.

The calibration file, cvqa_config.xml was saved in CVQA Camera Calibration\config.  

