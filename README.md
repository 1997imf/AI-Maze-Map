# AI Maze Lab

Tabular Q-learning (NumPy, from scratch) on a configurable 8x8 maze, with a native SwiftUI
visionOS app that visualizes the **real** training run over WebSocket. Every number, chart and
heatmap in the UI is derived from the Python engine; with the engine offline the UI shows an
"Engine offline" state and empty panels - nothing is simulated or pre-baked.

```
engine/mazelab/   maze.py (env)  agent.py (Q-learning)  trainer.py  analytics.py  session.py (protocol)
engine/server.py  WebSocket server (127.0.0.1:8765)
VisionApp/        SwiftUI visionOS app (AIMazeLab.xcodeproj)
tests/            pytest suite (engine, session, WebSocket end-to-end)
run_demo.py       headless training demo
```

## Run

```bash
pip install -r requirements.txt
python3 -m pytest -q tests                # engine tests
python3 engine/server.py --seed 42        # start the engine

# build the visionOS app (Xcode must be installed; xcode-select may point at CommandLineTools)
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodebuild -project VisionApp/AIMazeLab.xcodeproj -scheme AIMazeLab \
  -destination 'generic/platform=visionOS Simulator' -derivedDataPath VisionApp/build \
  CODE_SIGNING_ALLOWED=NO build
xcrun simctl boot "Apple Vision Pro"
xcrun simctl install booted VisionApp/build/Build/Products/Debug-xrsimulator/AIMazeLab.app
xcrun simctl launch booted com.example.AIMazeLab
```
Or open `VisionApp/AIMazeLab.xcodeproj` in Xcode and Run on the Apple Vision Pro simulator.
The simulator reaches the engine at `ws://127.0.0.1:8765`. For a physical device, run the engine
with `--host 0.0.0.0` (no auth - trusted network only) and set the URL via the ENGINE pill in the app.
A physical Vision Pro additionally needs a signing team and bundle id (`com.example.AIMazeLab` is a placeholder).

## Protocol (JSON text frames)

Client -> engine: `{"cmd": ...}` with `start{episodes}`, `pause`, `resume`, `stop`, `reset` (clears Q-table +
analytics), `reset_maze` (agent to start, clears visit counts, keeps Q-table), `set_layout{name}`,
`set_params{alpha,gamma,epsilon,epsilon_min,epsilon_decay}`, `set_speed{step_delay}` (0 = no per-step events),
`run_agent`, `human_start`, `human_move{action: up|down|left|right}`, `get_state`.

Engine -> client: `maze`, `training` (summary stats, Q-values, visit counts, reward series, learned path,
params; `summary.source` is always `"real_training"`), `step`/`episode_start` (live agent movement),
`status`, `race`, `run_done`, `speed`, `error`.
