# Vocaconcert (FR)
Projet d'installation final

## Logiciels utilisés
[Téléchargements](./documentation/sources.md)

Portable :
~~- VSeeFace (fuite de mémoire) pour le rendu du modèle~~
- VNyan (recommandé) pour le rendu du modèle
- XR-Animator pour la capture de mouvement (mocap) via MediaPipe

Non portable :
- OBS (profil situé dans `/SeeFaceOBS`) pour la caméra virtuelle et la composition (installez les plugins Kinect webcam et Spout2)

VRM models stored in `/avatars`

## Configuration (webcam)
[Configuration](./documentation/setup.md)

- Kinect v2 -> OBS n° 1, caméra virtuelle
- Caméra virtuelle (ou webcam dédiée) -> XR-Animator
- XR-Animator VMC -> VSeeFace/VNyan
- Capture avec fond transparent (VSeeFace) / Spout2 (VNyan) -> OBS n° 2, scène
- Scène -> projection sur écran

# Vocaconcert (EN)
Installation final project

## Used software
Portable:
~~- VSeeFace (memory leak) for model render~~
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