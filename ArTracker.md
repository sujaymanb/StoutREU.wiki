## ArTracker
Uses opencv contrib module aruco library to detect ar markers and deal with them

### Memberes
* **const float arucoSquareDimensions** : constant to set size of ar marker.  default: 0.066f (meters)
* **IColorFrameReader\* reader** : Gets color frames from the kinect

#### private
* **cv::Mat cameraMatrix** : camera matrix for calibration
* **cv::Mat distCoefficients** : distortion coefficients (calibration)

### Methods
#### public
* **ArTracker()** : constructor, init reader and call load calibration file
* **~ArTracker()** : destructor, release reader
* **void GetARPosition(cv::Vec3d& armTranslation, cv::Vec3d& bowlTranslation)** : out: armTranslation, bowlTranslation. Reads AR markers and estimates pose.  Returns the translation of the arm and bowl markers.

#### private
* **bool getKinectData(cv::Mat& colorMat)** : out: colorMat. read frame data from kinect
* **bool loadCameraCalibration(std:string name)** : 'name' : calibration file path.  Load calibration settings.


