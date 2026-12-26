# CLAUDE.md

TrackDeform3D (IROS 2026): 3D keypoint graphs of ropes, branched ropes, fabric and T-shirts tracked in RGB-D video, using the robot gripper poses as anchors. Python, CPU only, no ROS.

## Layout
- `dlo_tracking.py`, `bdlo_tracking.py`, `fabric_tracking.py`, `cloth_tracking.py`: one driver per object; per clip: track, render a video, write `summary.txt`. `run_all.sh` has the four sample commands.
- `initialization/` keypoints and topology on the first frame; `tracker/` per-frame anchors and constrained optimization; `utils/` loading, metrics, video.
- `datasets/`: the authors' results for 1030 clips (format in `datasets/README.md`).
- `deform_with_hands/`: hand-held application; needs HaMeR and the licensed MANO model.

## Docker
- `docker/fetch_data.sh <dir>` downloads the four sample chunks (9.9 GB, Google Drive).
- `Dockerfile` header has the build and run commands. `input_data/`, `datasets/` and `output/` are mounted, not copied.
- `docker/run_demo.sh`: `CLIP_SECONDS` (10 as in `run_all.sh`, 5 as in `datasets/`), `SKIP_TRACKING=1` for the evaluation only.
- `docker/evaluate.py`: metrics from the saved arrays, without the repository's metric code; prints `[demo] RESULT`.
- `docker/requirements.lock`: versions used (upstream does not pin any).

## Notes
- A clip starts with a new initialization. The T-shirt initialization fails on frame 150 of the sample, so `CLIP_SECONDS=5` ends with FAIL.
- Raw (`3d_keypoints.npz`) arrays are used for metrics; smoothed ones only for video.
