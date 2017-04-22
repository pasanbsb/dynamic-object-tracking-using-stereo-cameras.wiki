Welcome to the dynamic-object-tracking-using-stereo-cameras wiki!

# Camera calibration
The proposed system uses stereo cameras to calculate 3D information of a scene. The stereo cameras should be fully calibrated to obtain the parameters that allow calculating 3D information of a scene. 
The problem of camera calibration is to compute the camera extrinsic and intrinsic parameters. The extrinsic parameters of a camera indicate the position and the orientation of the camera with respect to the coordinate system, and the intrinsic parameters characterize the inherent properties of the camera optics, including the focal length, the image center, the image scaling factor and the lens distortion coefficients. The number of parameters to be evaluated depends on the camera model being utilized.

# Calculate object depth
In this project we use 3D viewing and range obtaining ability by using two cameras. The distance between the lenses in a typical stereo camera (the intra-axial distance) is about the distance between one's eyes (known as the intra-ocular distance) and is about 6.35cm. Normally by setting up cameras as shown in figure we can obtain depth using a special formula. This process is known as Triangulation.

![stereo-cameras](https://image.ibb.co/dJBnt5/stereo_cameras.png)

For the calculation to work, the two cameras MUST be set according to Figure and following rules:
1. Two cameras must be parallel to each other
2. The baseline connecting the center of two cameras must be perpendicular to the line of sight of the cameras
The depth of the object can be found and calculated by [3]
`Depth of object =  (Distancebetweencameras*focallengthofcamera)/(Disparity*widthbetweenpixels)`
We can represent their position in a world map by obtaining 3D position of the object.

# Distinguish objects with depth
If the color is only used to identify objects the system is not able to identify similar color objects. As a solution relative distance between objects is used as the second parameter to identify objects. Figure 1 shows an experiment done with two linear cameras to simulate the problem.

Although objects are similar in color the first object is tracked and the system distinguishes it by the intensity difference in depth map. This improves the tracking accuracy. The observed minimum distance difference between two objects that system can distinguish was 2ft.

![Figure 1](<a href="https://imgbb.com/"><img src="https://image.ibb.co/dkwvD5/depth1.png" alt="depth1" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>free photos upload website</a><br />)