# OR1ON Controller Bridge

A first-stage, **read-only** Quest 3S WebXR controller telemetry experiment.

## What it does

- The Quest page starts a WebXR immersive session and reads the left/right XR input sources.
- It sends controller axes and button states to a PC receiver using PeerJS data connections.
- The PC receiver displays the readings.

## What it does NOT do

- It does not inject inputs into Animal Company or any other game.
- It does not press buttons or move the game character.
- It does not connect to the headset over USB.
- It does not send screenshots, passwords, API keys, or Gemini credentials.

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish the site.

## Test

1. On the Windows PC, open `https://dafrogofwar-ai.github.io/OR1ON-Controller-Bridge/receiver.html`.
2. On Quest 3S, open `https://dafrogofwar-ai.github.io/OR1ON-Controller-Bridge/`.
3. Copy the PC receiver Peer ID into the Quest page and press **Connect to PC**.
4. Press **Enter VR** on the Quest page.
5. Move the joysticks and squeeze triggers. The PC receiver should update.

Both devices need internet access for PeerJS signaling. The controller data channel is peer-to-peer when network conditions allow; some networks may block direct connections. Do not share the receiver Peer ID publicly.

## Notes

- WebXR requires HTTPS and a compatible browser/device.
- Controller availability and button/axis mapping can vary by headset/browser. The page displays raw Gamepad API values rather than assuming a universal mapping.
- This is an experimental telemetry prototype. End the VR session when finished.
