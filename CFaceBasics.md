## CFaceBasics
based on the microsoft FaceBasics example source code.  Does face tracking, gesture recognition and calls the arm.

### Defines
* **TESTING** : testing flag
* **SUCCESS** : value 1
* **FAILURE** : value 0
* **BOWL_OFFSET_X** : offset x for the bowl position given by the marker
* **BOWL_OFFSET_Y** : offset y for the bowl position given by the marker
* **BOWL_OFFSET_Z** : offset z for the bowl position given by the marker
* **MOUTH_OFFSET_X** : offset x for the mouth position given by the marker
* **MOUTH_OFFSET_Y** : offset y for the mouth position given by the marker
* **MOUTH_OFFSET_Z** : offset z for the mouth position given by the marker

### Enum
* **EatingMode** : which mode is the arm in
  * SoupMode
  * ScoopMode
  * DrinkMode


* **State** : for state machine
  * WaitForEyesClosed
  * ArmMovingTowardBowl
  * WaitForMouthOpen
  * ArmMovingTowardMouth
  * StopAllMovement

### Constant
* **static const int cDepthWidth** : 512.  Width of Kinect depth frame
* **static const int cDepthHeight** : 424. Height of Kinect depth frame
* **static const int cColorWidth** : 1920.  Width of kinect color frame
* **static const int cColorHeight** : 1080.  height of kinect color frame

### Methods
#### public
* **CFaceBasics()** : constructor
* **~CFaceBasics()** : destructor
* **static LRESULT CALLBACK  MessageRouter(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)** : handles window message
* **LRESULT CALLBACK DlgProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam)** : handles window message for class inst
* **int Run(HINSTANCE hInstance, int nCmdShow, JacoArm& arm)** : entry into the face thread

#### private
* **HRESULT GetMouthPosition(IBody\* pBody, CameraSpacePoint\* mouthPosition)** : In: kinect body data.  Out: mouth position.  Currently based on head joint position with offset.
* **void Update(JacoArm& arm)** : Main processing function. Gets new frames
* **HRESULT InitializeDefaultSensor()** : Init the required kinect sensors.
* **void DrawStreams(INT64 nTime, RGBQUAD\* pBuffer, int nWidth, int nHeight, JacoArm& arm)** : draws the face detection and gesture information on the window.
* **void ProcessFaces(JacoArm& arm)** : Process faces.
* **HRESULT GetFaceTextPositionInColorSpace(IBody\* pBody, D2D1_POINT_2F\* pFaceTextLayout)** : get the position for text
* **HRESULT UpdateBodyData(IBody\*\* ppBodies)** : update body data. ppBodies is the pointer for body data
* **bool SetStatusMessage(_In_z_ WCHAR\* szMessage, ULONGLONG nShowTimeMsec, bool bForce)** : set the message in status bar of the window
* **InterpretSpeechAndGestures(DetectionResult faceProperties[], CameraSpacePoint mouthPoints[], int iFace, JacoArm& arm)** : Main arm function checks. Check gesture information and commands from speeech to move arm if valid command is detected
* **HRESULT MapColorToCameraCoordinates(const ColorSpacePoint& colorsps, CameraSpacePoint& camerasps)** : Map color space point to camera space.

### Members
#### private
* **HWND m_hWnd** : window
* **INT64 m_nStartTime** :
* **INT64 m_nLastCounter** :
* **double m_fFreq** :
* **ULONGLONG m_nNextStatusTime** : 
* **DWORD m_nFramesSinceUpdate** :
* **ICoordinateMapper\* m_pCoordinateMapper** : Coordinate mapper object for kinect (convert between color, depth and camera frames)
* **IBodyFrameReader\* m_pBodyFrameReader** : reads body joint frames from kinect
* **IFaceFrameSource\* m_pFaceFrameSources[BODY_COUNT]** : face frames for number of bodies (BODY_COUNT)
* **IFaceFrameReader\* m_pFaceFrameReaders[BODY_COUNT]** : read face information
* **ImageRenderer\* m_pDrawDataStreams** : For direct2d GUI drawing
* **ID2D1Factory\* m_pD2DFactory** : For direct2d GUI drawing
* **RGBQUAD\* m_pColorRGBX** : frame for direct2d GUI drawing
* **CameraSpacePoint\* cameraSpacePoints** : points mapped from color space to camera space
* **IMultiSourceFrameReade\r* m_pMultiSourceFrameReader** : multi source frame reader (color and depth)
* **UINT16\* pDepthBuffer** : stores depth frame (for mapping)
* **int nColorWidth** : stores Width of received color frame from description (to check)
* **int nColorHeight** : stores Height of received color frame from description (to check)
* **int nDepthWidth** : stores Width of received depth frame from description (to check)
* **int nDepthHeight** : stores height of received depth frame from description (to check)
* **bool armMovingFlag** : not used right now
* **int mouthOpenCounter[BODY_COUNT]** : counter for BODY_COUNT bodies to check if mouth is open
* **int eyesClosedCounter[BODY_COUNT]** : counter for BODY_COUNT bodies to check if eyes are closed