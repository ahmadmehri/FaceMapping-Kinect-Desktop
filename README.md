# FaceMapping Desktop

FaceMapping Desktop is a Windows research application for mapping exposed surfaces with a first-generation Kinect. It shows a live RGB point cloud and analyses a paused capture to identify plane patches and orientation sets. The results appear as a colour-coded 3D cloud and a lower-hemisphere stereonet.

[**Download the Windows installer**](https://github.com/ahmadmehri/FaceMapping-Kinect-Desktop/releases/download/v2.9.1-public.1/FaceMapping-Kinect-Desktop-2.9.1-public.1-win-x64.exe) · [Versioned release and checksum](https://github.com/ahmadmehri/FaceMapping-Kinect-Desktop/releases/tag/v2.9.1-public.1)

For Kinect data capture directly on a phone, see [FaceMapping Standalone for Android](https://github.com/ahmadmehri/FaceMapping-Kinect-Android).

![Laboratory wall setup with a Kinect pointed at inclined panels and FaceMapping running on a laptop](01.png)

*Laboratory wall setup. The laptop displays the analysed point cloud and stereonet.*

## How it works

![Workflow showing Kinect depth acquisition, optional phone orientation, and desktop analysis](02.png)

*The Kinect measures surface geometry. The desktop app analyses the capture. An optional phone supplies magnetic heading and tilt.*

- **Kinect only.** The Kinect accelerometer provides an estimate of vertical. Dip directions are relative to the direction the Kinect faces.
- **With a phone.** A rigidly mounted Android phone running Compass Sensor Bridge can supply magnetic north and tilt over a trusted local network. Check mounting and heading against a reference before relying on the reported orientations.
- **Export.** Save an RGB point cloud as PLY and export plane and set results for offline analysis.

## Requirements

- Windows 10 version 2004 or later, or Windows 11, on an x64 PC with OpenGL-capable graphics.
- A first-generation Kinect for Windows sensor with external power and a USB connection.
- Microsoft .NET Framework 4.8, the [Visual C++ v14 x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe), and the legacy [Kinect for Windows Runtime v1.8](https://www.microsoft.com/en-us/download/details.aspx?id=40277). Microsoft lists older Windows versions for the runtime, so check that the Kinect connects on your PC.

## Getting started

1. Disconnect the Kinect USB cable, install the Microsoft Kinect runtime and the Visual C++ x64 Redistributable, and restart Windows if prompted.
2. Power the Kinect and connect it to the PC. Install FaceMapping as an administrator to make it available from the Start menu.
3. Open FaceMapping, confirm that the live point cloud appears, and select **Pause view** to analyse a frame. Use **Save PLY snapshot** or **Export results** to keep the output.

The desktop application is developed by Seyedahmad (Ahmad) Mehrishal at Rockbench.
