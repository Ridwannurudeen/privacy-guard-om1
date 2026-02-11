# Privacy Guard Pro

A real-time visual privacy firewall for the [OpenMind OM1](https://github.com/OpenMind/OM1) robot platform.

![Privacy Guard Cover](privacy_guard_cover.png)

## What it does

Privacy Guard uses YOLO object detection to identify privacy-sensitive objects in the robot's camera feed (laptop screens, phones, keyboards, documents, IDs) and immediately diverts the robot's gaze to protect human privacy.

### Three operational modes

| Mode | Description | Scan Rate |
|------|-------------|-----------|
| **Active Scan** | Primary mode - continuously scans for privacy threats and reacts immediately | 2 Hz |
| **Alert** | Heightened sensitivity after repeated breaches - stream killed, head locked | 2 Hz |
| **Night** | Reduced sensitivity for low-light/after-hours - only HIGH severity threats | 0.5 Hz |

### Threat classification

Objects detected by YOLO are classified into threat levels:

- **HIGH**: laptop, tv, keyboard (immediate `look_away`)
- **MEDIUM**: cell phone (evaluate context)
- **LOW**: mouse, book, remote (monitor only)

### Automatic mode transitions

- **Active Scan -> Alert**: 5+ consecutive HIGH threat frames or `CRITICAL PRIVACY BREACH`
- **Alert -> Active Scan**: user says "resume scanning", "all clear", "stand down"
- **Active Scan -> Night**: user says "night mode", "sleep mode", "goodnight"
- **Night -> Alert**: critical threat even in night mode

## Architecture

```
Camera Feed -> YOLO v8s -> Privacy Threat Classifier -> LLM Cortex -> Actions
                                    |
                          Threat Report Generator
                          (direction, severity, streak)
```

### Components

- **VLM Privacy Detector** (`src/inputs/plugins/vlm_privacy_detector.py`): YOLO-based input plugin that generates structured privacy threat reports
- **Privacy Guard Action** (`src/actions/privacy_guard/`): Action interface with ROS2 and WebSocket connectors for executing `look_away`, `resume`, `stop_stream` commands
- **Config** (`config/privacy_guard.json5`): Multi-mode JSON5 configuration with system prompts, governance rules, and transition logic

## Installation

Requires the [OM1 runtime](https://github.com/OpenMind/OM1) installed.

```bash
pip install -r requirements.txt
```

## Configuration

The main config file is `config/privacy_guard.json5`. Set your API key:

```bash
export OPENMIND_API_KEY=your_key_here
```

Or update the `api_key` field in the config.

## Running

### On physical hardware

Import the `privacy_guard.json5` config into the OM1 runtime or upload it directly to the [OpenMind App Store](https://portal.openmind.org/om-config).

### In Gazebo simulation

No physical robot required. Use the simulation-ready config:

```bash
# 1. Launch Gazebo with the OM1 simulation environment
ros2 launch go2_sdk sensor_launch.py use_sim:=true

# 2. Run OM1 with the Gazebo config
python main.py --config config/privacy_guard_gazebo.json5
```

The Gazebo config uses `camera_index: 10` to read from the virtual camera device that Gazebo streams to via ffmpeg. Everything else (threat detection, mode transitions, actions) works identically to physical hardware.

See the [OM1 Gazebo docs](https://docs.openmind.org/simulators/gazebo) for full simulation setup instructions.

## Testing

```bash
pytest tests/ -v
```

The test suite covers the VLM detector, action interface, and both ROS2 and WebSocket connectors.

## App Store

This app is published on the OpenMind BrainPack App Store. You can find it under the **Security** category.

### Supported platforms

| Platform | Config | Notes |
|----------|--------|-------|
| Unitree Go2 | `privacy_guard.json5` | Physical hardware, camera index 0 |
| Unitree G1 | `privacy_guard.json5` | Physical hardware, camera index 0 |
| TurtleBot | `privacy_guard.json5` | Physical hardware, camera index 0 |
| Gazebo (sim) | `privacy_guard_gazebo.json5` | No hardware required, camera index 10 |

## License

MIT
