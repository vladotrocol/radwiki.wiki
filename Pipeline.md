The Sefaira plugin will be installed with the Maxwell plugin as a dependency.

The process begins in the 3D modelling software where the user designs their model, places the appropriate materials and positions the camera.

The Sefaira tool, when invoked, automatically exports the model as a MXS (maxwell Scene) file. This file also holds the properties of the default camera.

The scene file is then uploaded to the main server.

The process now moves away from the modelling software and can be taken over by automated scripts.

The first step is to send the Maxwell scene to the rendering nodes in order to generate an HDR rendered image which is returned to the main server.

This HDR image is then processed by some tools provided by the Radiance pack which generate the luminance map and convert all outputs to a more user friendly format such as BMP for easy display.

The files are then reorganised and the output is sent back to the user.

The possible output can include:

* A high quality photo-realistic image
* A luminance color map
* A luminance contour map


