# Vocaconcert
Installation final project

## Used software
Portable:
- VSeeFace (memory leak) for model render
- VNyan (preferred) for model render
- XR-Animator for mediapipe mocap

Non-portable:
- OBS (profile in `/SeeFaceOBS`) for virtual camera and compositing (install kinect webcam and spout2 plugins)

VRM models stored in `/avatars`

## Setup (webcam)
- Kinect v2 -> OBS #1, virtual camera
- virtual camera (or dedicated webcam) -> XR-Animator
- XR-Animator VMC -> VSeeFace/VNyan
- VSeeFace transparent capture / VNyan spout2 -> OBS #2, scene
- scene -> project to screen