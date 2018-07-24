## JacoArm
Interface to the arm. Send commands to the arm.

### External
* **cv::Vec3d bowlVec** : translation vector of the bowl AR marker

### Methods
#### public
* **JacoArm(cv::Vec3d armVec)** : constructor, initializes arm api
* **~JacoArm()** : destructor, closes arm api
* **int WaitForArmMove()** : Wait for arm to stop moving (trajectory complete), timeout in 10 s
* **int MoveArm(float x, float y, float z)** : Move arm to given x, y, z
* **int MoveToNeutralPosition()** : move the arm to set neutral position (relative to bowl)
* **int Scoop()** : perform a scoop animation
* **int Soup()** : perform a soup animation
* **void KinectToArm(float kx, float ky, float kz, float\* x, float\* y, float\* z)** : convert Kinect coordinate to arm coordinate.  In: kx, ky, kz.  Out: x, y, z.  Currently works with fixed axis rotations.
* **int SendPoint(TrajectoryPoint pointToSend)** : send a trajectory point to the arm

### Members
#### public
* **float bowl_xpos** : x position of the bowl
* **float bowl_ypos** : y position of the bowl
* **float bowl_zpos** : z position of the bowl

#### private
* **float x_offset** : x offset of the arm (relative to the kinect)
* **float y_offset** : y offset of the arm (relative to the kinect)
* **float z_offset** : z offset of the arm (relative to the kinect) 