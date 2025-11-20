# Face-Swap Video Call (WebRTC + MediaPipe FaceMesh) - Prototype

This is a **prototype** web app that demonstrates a browser-based face swap (overlay an uploaded image onto your detected face) and sends the modified canvas as a video track over WebRTC using manual copy-paste signaling.

## How it works (high level)
- MediaPipe FaceMesh runs in the browser to track facial landmarks in real-time.
- The uploaded image is drawn on a canvas, positioned, scaled and rotated according to key facial landmarks (eyes and nose) to roughly match orientation and size.
- The canvas is captured with `canvas.captureStream()` and those video tracks are added to a `RTCPeerConnection`.
- Manual signaling: for this demo you copy the generated SDP (local) and paste it into the other peer's "Remote SDP" box, and vice versa (no signaling server included).

## Files
- `index.html` - main page
- `style.css` - simple styling
- `script.js` - main JS logic (FaceMesh, drawing, WebRTC)
- This repo is static and can be hosted on GitHub Pages.

## How to use
1. Host on GitHub Pages by uploading this repo into a new repository.
2. Open `index.html` (https://<your-user>.github.io/<repo>/).
3. Click **Start Camera** on both peers.
4. Upload the image you want to use as the "mask" on both sides (recommended: face-forward photo).
5. On the caller: click **Start Peer (Create Offer)** — copy the Local SDP and share it (e.g., via chat) with the callee.
6. On the callee: paste that SDP into "Remote SDP" field, then click **Answer Peer (Create Answer)**. Copy the callee's Local SDP and send back to the caller.
7. Caller: paste the callee SDP into the caller's Remote SDP field and click **Apply Remote**. Connection should establish and remote video appears.

## Notes & Limitations
- This is a prototype — the face overlay is an affine approximation and will not produce photorealistic deepfake results.
- No audio is added in this demo. Adding microphone tracks is possible but requires permission handling.
- Manual signaling is used to keep the prototype serverless. For a production app, add a signaling server (WebSocket / Firebase / WebRTC DataChannel + server) to exchange SDP/ICE automatically.
- Performance and realism vary by device and image quality.
- Respect privacy & consent: do not impersonate others without permission.

## License
MIT - feel free to adapt for learning and prototyping.
