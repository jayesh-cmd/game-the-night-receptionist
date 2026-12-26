# The Night Receptionist

First-person 3D horror web game built as a static HTML/Three.js project (`The Night Receptionist.html` plus local `.mp3` and `.mp4` assets).

## How to Run

Start a local static server inside this folder (opening the `.html` file directly via `file://` may block video/audio):

```bash
python3 -m http.server 8000
```

Then open in your browser:

- **Desktop:** `http://localhost:8000/The%20Night%20Receptionist.html` *(or use VS Code Live Server on `The Night Receptionist.html`)*
- **Mobile (same Wi-Fi):** find your computer's local IP (`ipconfig getifaddr en0` on macOS) and open `http://<YOUR_IP>:8000/The%20Night%20Receptionist.html`

## Hosting (Vercel / Static Hosts)

Deploy the entire folder (including all `.mp3` and `.mp4` files). Rename or copy `The Night Receptionist.html` to `index.html` (or add a rewrite to `/The Night Receptionist.html`) if your host serves `/` from `index.html`.
