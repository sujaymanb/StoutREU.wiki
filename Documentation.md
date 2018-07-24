# Classes
## CSpeechBasics
Handles speech recognition part using kinect and microsoft speech sdk

### Enum
* **enum Action**
  * ActionDrink
  * ActionFood
  * ActionBowl
  * ActionScoop
  * ActionStop
  * ActionReset
  * ActionNone

### External
* **extern Action ActionsForJaco** : Communication between threads to determine which action is required currently
* **extern IKinectSensor\* m_pKinectSensor** : Kinect Object

### Methods
#### Public
* **CSpeechBasics()** : constructor
* **~CSpeechBasics()** : destructor
* **int Run(HINSTANCE hInstance, int nCmdShow)** : entry point for the speech thread.  Creates handler.
#### private
* **HRESULT StartKinect()** : to start the kinect sensor (for speech)
* **HRESULT InitializeSpeech()** : Init speech
* **HRESULT CreateSpeechRecognizer()** : Speech recognizer to read audio and stream data
* **HRESULT LoadSpeechGrammar()** : load speech grammar
* **HRESULT StartSpeechRecognition()** : start recognition asynchronously
* **void ProcessSpeeech()** : process triggered speech recognition events
* **Action MapSpeechTagToAction(LPCWSTR pszSpeechTag)** : Maps specific tag to action

### Members
#### Private
* **static LPCWSTR GrammarFileName** : grammar file path
* **HWND m_hWnd** : for windows dialog window
* **IAudioBeam\* m_pAudioBeam** : audio beam from kinect
* **IStream\* m_pAudioStream** : IStream derived from audio beam used to read audio samples
* **KinectAudioStream\* m_p16BitAudioStream** : Convert audio stream
* **WAITABLE_HANDLE m_hSensorNotification** : handle for sensor notifications
* **ISpStream\* m_pSpeechStream** : Stream given to speech recog engine
* **ISpRecognizer\* m_pSpeechRecognizer** : The speech recognizer object
* **ISpRecoContext\* m_pSpeechContext** : Speech recognizer context
* **ISpRecoGrammar\* m_pSpeechGrammar** : Speech grammar
* **HANDLE m_hSpeechEvent** : Event triggered when speech is detected