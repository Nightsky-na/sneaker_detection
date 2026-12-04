# แTะ Detection (Sneaker / Footwear Detection)

A webcam app that checks what shoes a person is wearing. The browser grabs a
frame from the webcam every second, sends it to a FastAPI service, and a YOLO
object detector (Ultralytics) draws boxes on the frame and returns the top
class. The UI shows the annotated frame, the class name, and a **PASS** /
**FAIL** badge: PASS only when the detected class is `Boot`. In practice it
works as a dress-code gate for formal footwear (the old home page is titled
"Formal Footwear Detection"; "แTะ" is a pun on the Thai word for sandals).

Built as a course project for ITCS498 Special Topics in Computer Science
(B.Sc. ICT, Mahidol University) by
[Kontawat Wisetpaitoon (Meng)](https://github.com/Nightsky-na).

## Architecture

```
Browser (React, :3000)                     FastAPI service (:8000)
┌──────────────────────────┐   POST /class  ┌────────────────────────────────┐
│ react-webcam screenshot  │ ─────────────▶ │ PIL.Image ← uploaded JPEG       │
│ every 1 s (JPEG, form    │  multipart     │ YOLO('./weight/yolov5s_best_   │
│ field "file")            │  "file"        │       100.pt')(img)            │
│                          │ ◀───────────── │ first box → class name         │
│ annotated frame + class  │  JSON          │ result.plot() → PNG → base64   │
│ + PASS (Boot) / FAIL     │  {Class,Image} │                                │
└──────────────────────────┘                └────────────────────────────────┘
```

| Part | Where | What it does |
| --- | --- | --- |
| Front-end | `front-end/my-react-app/` | Create React App + React 18, `react-webcam`, `react-bootstrap`. `src/components/WebcamImage.js` captures frames, posts them to `http://0.0.0.0:8000/class`, and renders the result. |
| Back-end | `service_api/app.py` | FastAPI app with CORS for `localhost:3000/3001`. Two endpoints: `POST /` returns the annotated frame as `image/png`; `POST /class` returns `{"Class": ..., "Image": <base64 PNG>}`, or `{"Class": "No object detected", "Image": ""}` when nothing is found. |
| Model | `service_api/weight/yolov5s_best_100.pt` (not in git) | Custom-trained YOLO weights loaded with `ultralytics.YOLO`. The file name suggests a YOLOv5s base; the class list lives inside the weights, and the front-end only relies on the `Boot` class. |

## Running it

You need Python 3 and Node.js/npm. Run the back-end and front-end in two
terminals.

### Back-end (FastAPI)

1. Install dependencies (the list is in `requirements.txt` at the repo root):
   ```bash
   pip install -r requirements.txt
   ```
2. Download the trained weights from
   [Google Drive](https://drive.google.com/drive/folders/1yOfeCUAxDgyx53tuuUmuoTjA4-e2TW18?usp=share_link)
   and place them so this path exists:
   ```
   service_api/weight/yolov5s_best_100.pt
   ```
   (`app.py` loads `./weight/yolov5s_best_100.pt` relative to `service_api/`.)
3. Start the server from `service_api/`:
   ```bash
   cd service_api
   uvicorn app:app            # add --reload while developing
   ```
   It listens on port 8000, which is where the front-end sends frames.

### Front-end (React)

```bash
cd front-end/my-react-app
npm install
npm start                    # http://localhost:3000
```

Other scripts in `package.json`: `npm run build`, `npm test`.

Allow camera access in the browser. The front-end posts to
`http://0.0.0.0:8000/class`, hardcoded in `src/components/WebcamImage.js`; if
your browser cannot reach `0.0.0.0`, change it to `http://localhost:8000/class`.

### What was checked for this README

- `service_api/app.py` compiles (`python3 -m py_compile`), and the endpoints,
  weight path and CORS origins above are copied from it.
- The npm scripts (`start`, `build`, `test`, `eject`) are read from
  `package.json`.
- Not verified here: a full install and run, or that the Google Drive link
  still works. The weights are not in the repo, so the server will not start
  without them.

## Screenshots

There is no screenshot or demo recording in the repo yet.

## What I would improve next

- **Config, not constants:** read the API URL from `REACT_APP_API_URL` and the
  weight path from an environment variable instead of hardcoding them.
- **Use every detection:** the API reports only `boxes[0]`; return all boxes
  with confidences and let the UI decide.
- **Narrow the error handling:** `/class` wraps everything in a bare `except`,
  so a real server error looks like "No object detected".
- **Lighter streaming:** replace the 1 s polling loop of full JPEG uploads with
  a WebSocket or smaller frames, and skip a request while the previous one is
  still in flight.
- **Clean up:** remove unused components (`Profile.js`, `Navbar/`,
  `WebcamImage-old/`, `pages/Homepage/`), unused imports in `app.py`, and pin
  versions in `requirements.txt`.
- **Reproducibility:** add the training notebook/config, the class list, and
  evaluation metrics for the weights, plus a Dockerfile and a screenshot.
