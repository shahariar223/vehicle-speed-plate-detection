# vehicle-speed-plate-detection
A computer vision-based vehicle speed estimation and license plate detection system using YOLO, ByteTrack, OCR, and homography. Detects vehicles, reads number plates, estimates speed, and identifies speed violations from traffic camera footage.

# Vehicle Speed and License Plate Detection

An 8th-semester project that reads license plates, estimates each vehicle's speed and flags speed violations from a single traffic-camera video.

![Demo](demo_10s.gif)

*10-second demo: green boxes are normal vehicles; vehicles at or above 55 km/h get a red box and a VIOLATION tag.*

> **Source code:** kept in a private repository. It is available to my supervisor and on request (see Contact below).
>
> **Disclaimer:** speeds are estimates from a single calibrated camera and were not validated against a reference device. This is an academic prototype, not an enforcement-grade system.

## What it does

- Detects license plates with **YOLO11** (and, in a second version, **YOLOv8**)
- Tracks every vehicle across frames with **ByteTrack**
- Reads each plate with OCR and improves accuracy by voting per character over many frames, with UK plate-format correction
- Estimates speed in km/h using a **homography** (pixels to metres) calibrated from 4 road points
- Identifies the vehicle type (car, bus, truck, motorcycle)
- Flags vehicles at or above the speed limit (55 km/h in the demo) with a red box and a `VIOLATION` tag, and shows a running violation count
- Logs every vehicle to Excel (plate, min/max speed, type, violation status) and saves an annotated video

## Pipeline

```
Video -> YOLO plate detection + ByteTrack -> crop & enhance -> OCR -> per-character voting
      -> homography (pixels to metres) -> speed (km/h) -> vehicle type -> violation flag
      -> annotated video + Excel report
```

## Results (one 60-second test video, no ground truth)

These numbers only compare the two runs with each other; they are not accuracy measurements.

| Metric | YOLO11 | YOLOv8 |
|---|---|---|
| Plates logged | 35 | 34 |
| Plates in valid UK format | 32 | 30 |
| Speed violations (>= 55 km/h) | 9 | 8 |

Both versions read 28 plates identically and differed on only 3 borderline violations (all within about 1.5 km/h of the limit).

## Limitations

- Speed calibration relies on an assumed lane width and counted lane dashes
- No validation against radar or GPS
- Vans have no class in the COCO vehicle model, so they appear as car or truck
- Tested on one video and one camera angle; not tested at night or in rain

## Tech

Python, OpenCV, Ultralytics YOLO, ByteTrack, fast-plate-ocr, NumPy, pandas, openpyxl. Pre-trained open-source models were used (they were not trained from scratch); the work of this project is the integration, calibration, speed estimation and violation logic.

## Credits

Video footage: *add the original source and author here*.

## Contact

Shahariar Sultan | shahariarsultan321@gmail.com | LinkedIn: [](https://www.linkedin.com/in/shahariarsultan/)
