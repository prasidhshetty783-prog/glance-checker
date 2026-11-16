# Glance Checker

A browser tool that measures driver eye glances from a phone video and checks them against the NHTSA visual-manual distraction criteria. Built for the AENG 545 "Backseat Drivers" in-vehicle interface study (University of Michigan–Dearborn).

## What it measures, per task

- Number of off-road glances
- Mean glance duration (pass if < 2.0 s)
- Glances longer than 2.0 s (pass if no more than 15% of glances, rounded up)
- Longest glance
- Total eyes-off-road time, TEORT (pass if ≤ 12.0 s)
- Across participants: share who pass each task (NHTSA: ≥ 85%, i.e. 21 of 24)

## How it works

Google's MediaPipe Face Landmarker runs in the browser and tracks the head and irises in every frame. A 2-second calibration per participant (looking at the road, then at the screen) teaches the tool what "eyes on road" looks like for that person. Each frame is then labelled on-road or off-road, and runs of off-road frames become glances. Video never leaves the laptop.

## Interface

A four-step guide in the header (Video → Calibrate → Mark tasks → Review & save) shows where you are. Calibration tiles show what is captured and a quality meter rates how well on-road and off-road looks are separated. The task list shows running, passed and failed tasks. Results open with summary tiles and a glance profile per task, with bars against the 2 s line. A built-in **Connect a phone** guide covers recording, Phone Link (Android + Windows 11) and webcam apps (Camo, DroidCam, Iriun).

## Use

1. Download `index.html` and open it in Chrome. It needs internet the first time to load the tracker.
2. Record the driver with a phone on the dashboard (60 fps if possible), then **Load phone recording**. Live mode also works if the phone is connected as a webcam (Windows Phone Link, Camo or DroidCam).
3. Calibrate: press `1` while the driver looks at the road, `2` while they look at the screen.
4. Mark tasks: `S` to start, `E` to end. `Space` plays/pauses.
5. Save the participant, download the CSV. Export/import JSON to merge teammates' sessions.

## Validate before use

Hand-code glances for one recording and compare. Tune **Road zone size** until they agree, then keep the settings fixed for every participant and report them.

## Limits

- On-road vs off-road only. It does not say which part of the screen was viewed.
- Accuracy depends on frame rate (shown on screen) and camera angle.
- Not a replacement for an eye tracker or the full NHTSA protocol with 24 drivers.
