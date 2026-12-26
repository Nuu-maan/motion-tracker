# Motion Tracker

One HTML file that follows a person, face or moving object in a webcam feed or a video file, and turns it into a smoothly framed shot. Nothing is installed and no video leaves the computer.

## Open it

1. Download `index.html` and open it in Chrome or Edge (Firefox works but is slower).
2. Stay online the first time: the detection models (about 17 MB) come from jsDelivr, with unpkg as a fallback, and failed downloads are retried.
3. Click **Webcam** and **Start camera**, or **Upload Video** and drop in a file.

If the camera is blocked, click the camera icon in the address bar and choose Allow. On Windows also check Settings > Privacy & security > Camera; on macOS, System Settings > Privacy & Security > Camera. Close Zoom, Teams or OBS if they hold the camera.

## What it does

- Follows a full body, upper body, face or any moving object, and falls back between them in Auto.
- Click a person, or press their number, to lock on. Unlock to let it choose again.
- Frames the subject on the left third, center or right third, with head room, in 16:9, 9:16 or 1:1.
- Holds the shot for 2 s when the subject is lost, then eases back to wide. Zooms in after 10 s of stillness.
- Shows pan, tilt and zoom from -100 to 100 and the last 20 commands, ready to copy.
- Webcam: records the framed view.
- Video files: side-by-side playback at 0.25x to 1x, a tracked/lost timeline, and exports of the framed video, the original with the box, and the box as CSV or JSON.

## Formats and limits

- MP4, MOV, MKV, WebM and TS open. AVI, WMV and FLV need converting first (HandBrake or VLC).
- H.265 and ProRes depend on the browser and the computer.
- Files the browser cannot play directly, such as TS, are converted in memory, so above about 2 GB they may fail.
- One minute of 1080p tracks in about 45 s on a mid-range GPU and exports in about 20 s.
- If the graphics driver resets, the detectors restart and tracking carries on.
- The pan, tilt and zoom numbers are shown and exported, but not sent to a real camera.

## Check it

Open `index.html#selftest`. It runs the tracking and framing logic on made-up data and reports "Self-check passed." CI runs the same check in headless Chrome on every pull request.
