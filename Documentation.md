# Main
* The main entry is in the runner.cpp file.  This is where the threads are started.

# Classes
* [CSpeechBasics](https://github.com/sujaymanb/StoutREU/wiki/CSpeechBasics)
* [JacoArm](https://github.com/sujaymanb/StoutREU/wiki/JacoArm)
* [ArTracker](https://github.com/sujaymanb/StoutREU/wiki/ArTracker)
* [CFaceBasics](https://github.com/sujaymanb/StoutREU/wiki/CFaceBasics)

# Kinova SDK
For the kinova sdk, the following files are needed (windows only):
* CommandLayer.h
* CommunicationLayerWindows.h
* KinovaTypes.h
* CommandLayerWindows.dll
* CommunicationLayerWindows.dll
* CommandLayerEthernet.dll
* CommunicationLayerEthernet.dll

# Aruco Markers
The markers we are using are 0.066 m.  If you print out your own markers, make sure to measure it precisely and change the size in the ArTracker.h header. We are using the DICT_4X4_50 dictionary for the markers.  Make sure to use the correct ID markers or change them in the header file.