# ETCAS

Created by **Omar GH (Omar Ghazala)**

**Environmental Traffic Collision Awareness System** is a desktop lab for studying synthetic street traffic, inspecting recorded video and experimenting with virtual motion. The application runs locally on CPU. No live input, navigation, vehicle control or GTA integration is included.

![Traffic display](screenshots/traffic.png)

## Raspberry Pi quick start

The **ETCAS-0.1.0-Pi-arm64-py311.zip** kit targets Raspberry Pi OS **Bookworm Desktop, 64-bit, CPython 3.11**. Use a graphical session, preferably 1024 × 600 logical pixels or larger. Hardware validation is pending. The kit contains the model, application wheel and ARM64 Python dependencies. From the folder containing the download, run

```sh
unzip ETCAS-0.1.0-Pi-arm64-py311.zip
cd ETCAS-Pi
sh scripts/install-pi.sh --system-deps
.venv/bin/etcas
```

The system dependencies option uses sudo and apt with network access to install Python venv and desktop libraries. Omit that option for an offline installation if those packages are already available. Run the installer as the desktop user. Keep the installation folder where it is after creating the environment. For later launches run `.venv/bin/etcas` from that folder.

If the desktop uses Wayland and Qt fails to start, try `QT_QPA_PLATFORM=xcb .venv/bin/etcas` in a session with XWayland. A 32-bit OS or a different Python ABI cannot use this wheelhouse. For another 64-bit desktop release try the source installer below, which requires compatible wheels on PyPI.

## Windows quick start

Extract **ETCAS-0.1.0-Windows-x64.zip** completely and launch **ETCAS/ETCAS.exe**. Keep the adjacent _internal folder intact. This portable development build is unsigned. No Python installation is needed.

## Source and Python installation

Use Python 3.11 or newer with compatible binary dependencies. Python 3.11 is the tested version. From the repository root in Windows PowerShell run

```powershell
.\scripts\install.ps1
.\.venv\Scripts\etcas.exe
```

On ARM64 Linux run `sh scripts/install-pi.sh --system-deps` from the source checkout to use PyPI. On other desktops create a virtual environment and install the package.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/python -m etcas
```

The standalone wheel also works with `python -m pip install etcas-0.1.0-py3-none-any.whl` inside a virtual environment. Use `python -m etcas` to launch. The application wheel is platform independent. Its runtime dependencies include compiled libraries.

## First session

1. **Traffic** starts an offline demonstration. Pick Central crossing, School zone or Night works. Rain and fog reduce simulated speeds. A profile change resets the clock. Pause, advance 0.25 s with Step, reset or play at 0.5–4× speed. The blue car is fixed at the origin. Arrows show direction, circles mark people and squares mark barriers. The amber ring is a configurable distance threshold. The list includes all contacts on the simulated map, even beyond the outer range ring. Audio is optional and beeps on transition from clear to occupied.
2. **Video** accepts local MP4, AVI, MOV, MKV, M4V or WebM files supported by the packaged decoder. Opening analyzes frame one. Play, pause, advance one frame or restart. Adjust the confidence threshold for subsequent frames. Pause before exporting the processed prefix as CSV or JSON. Restart clears results. Each row holds a one-based frame number, threshold, processing milliseconds, mean confidence (empty when absent) and class counts. People, bicycles, cars, motorcycles, buses, trains, trucks, traffic lights and stop signs are included. Counts represent observations across frames. A single car in ten frames can contribute ten observations.
3. **Physics** shows three one-kilogram balls. Control gravity, restitution and initial height. Parameter changes reset the experiment. Follow height, velocity and kinetic, potential and total energy. The other two starting heights are 72% and 44% of the selected height.
4. **Diagnostics** shows process CPU, resident memory, last radar paint rate, uptime, latest frame statistics, recent UTC activity and errors. CPU can exceed 100% across cores. Video throughput uses processing time, excluding playback waits. Only visible simulations advance.
5. **Settings** switches theme and sound. F11 toggles full screen. The displayed profile folder contains etcas.db and errors.jsonl when errors occur. Settings and session events persist. The last 50 events are displayed. Close the app and back up or remove the profile folder to reset it. See [sample settings](examples/preferences.json) for stored keys. They are managed in the UI.

![Physics lab](screenshots/physics.png)

[Small-screen light theme](screenshots/light.png)

## Architecture

```mermaid
flowchart LR
  City[Deterministic street model] --> Radar[Qt traffic view]
  Files[Local recording] --> Worker[Qt worker]
  Worker --> CV[OpenCV decode + YOLOX Nano]
  CV --> Video[Annotated video + counts]
  CV --> Reports[CSV / JSON]
  Balls[Independent SI dynamics] --> Graphs[PyQtGraph + Qt]
  Shell[PySide6 shell] --> DB[SQLite settings + history]
  Shell --> Monitor[psutil + JSONL]
```

Python and NumPy handle the domain logic. The Qt timer advances visible virtual scenes. A single-flight worker limits decoding to one outstanding frame. Inference uses the bundled 416 × 416 ONNX model, letterboxing and class-wise nonmaximum suppression. Video data never enters either simulation.

## Verification

Windows build 26300, Intel family 6 model 154, Python 3.11.9, OpenCV 4.12, four OpenCV threads. [Raw results](benchmarks/windows.json) come from `python benchmarks/run.py`. The script generates a 640 × 360 MJPEG moving rectangle, warms up five frames and measures 100. It excludes rendering. The run occurred alongside release preparation. It measures the pipeline on simple imagery and does not quantify detection accuracy.

| Measurement | Observed |
|---|---:|
| Decode and inference throughput | 7.94 fps |
| Median / p95 processing | 125.06 / 142.31 ms |
| Peak sampled process RSS, benchmark only | 77.3 MiB |
| Process CPU | 239% |
| Ten-contact updates without rendering | 21,495/s |

29 automated tests passed locally with 100% core statement coverage. UI and launcher are excluded from the coverage calculation. A separate Qt test exercises the views and video worker. Windows portable smoke test passed. ARM64 dependencies resolved on the build host. Physical Pi performance, macOS and hosted CI are unverified.

## Development and release

Run `.\scripts\install.ps1 -Dev` on Windows or `sh scripts/dev.sh` on Linux, then activate the environment. For the optional real-image test, run `python scripts/sample.py sample.png` and set ETCAS_SAMPLE to the image path. The script fetches and verifies the OpenCV test fixture. Without it, that test skips. The normal app never downloads footage or models.

```sh
ruff check --config pyproject.toml src scripts tests benchmarks examples
ruff format --check src scripts tests benchmarks examples
python -m pytest --cov --cov-fail-under=85
python -m build --wheel
python scripts/pi_wheels.py
python scripts/package.py --pi build/pi-wheels
```

For Windows run `python scripts/freeze.py` then `python scripts/package.py` after building the wheel. Outputs go to dist. Run `dist\ETCAS\ETCAS.exe --smoke` to initialize the UI, infer on a blank frame and exit. See [acceptance checklist](docs/checklist.md).

## Limits and roadmap

Street traffic follows wrapped paths without traffic rules or crash dynamics. Range alerts are illustrative. Video detections can be missing or wrong. Playback slows to processing speed and has no audio or arbitrary seeking. Reports use memory proportional to frame count. Use short trusted clips. The physics lab uses constant gravity with instantaneous floor contacts and no air drag. Never rely on this application for driving or safety decisions.

Next priorities are on-device Pi benchmarking, longer recording tests and lower-memory report storage. See [contributing](CONTRIBUTING.md), [security](SECURITY.md), [MIT license](LICENSE) and [third-party terms](docs/third-party.md).

