# TalkrBot

A ROS 2 Humble workspace that turns short, ambiguous phrases from an AAC (augmentative and alternative communication) device into robot skill plans.

`"water yummy more"` → refined intent → `["go_to('fridge')", "grasp('water')", "go_to('user')", "place('water')"]`

## Pipeline

```
AAC device ── WebSocket :8765 / HTTP :8080
   │
   ▼
aac_node ── /aac_input ──▶ intent_refiner_node ── /refined_intent ──▶ groot_planner_node
                            (LLM + user profile)                       (LLM, skill grammar)
                                                                              │
                                                                         /skill_plan
                                                                              ▼
failure_handler_node ◀── /execution_feedback ── skill_executor_node ──▶ Nav2, arm controller
   │
   └─ asks the user, then replans                 perception_node ── /detected_objects
```

The language model never drives the robot directly. It can only return calls from a fixed set of skills (`go_to`, `grasp`, `place`, `wait`, `speak`), which the executor parses, runs one at a time and stops on the first failure.

## Packages

| Package | What it does |
|---|---|
| `talkrbot_aac` | WebSocket and HTTP input, normalised to `AACInput` |
| `talkrbot_llm` | Intent refinement, skill planning, execution memory |
| `talkrbot_planner` | Skill executor: Nav2 `NavigateToPose` and `FollowJointTrajectory` clients |
| `talkrbot_perception` | YOLOv8 detection, with depth projected to 3D through a pinhole model |
| `talkrbot_feedback` | Failure handling, speech, user profiles, task history and semantic search over it |
| `talkrbot_bt`, `talkrbot_bt_cpp` | Behavior tree execution; the C++ node publishes to Groot over ZMQ |
| `talkrbot_nav` | Mock robot, for running the pipeline without hardware |
| `talkrbot_msgs` | `AACInput`, `RefinedIntent`, `TaskCommand`, `DetectedObject`, `ExecutionFeedback` |

## Build

Needs Ubuntu 22.04 and ROS 2 Humble.

```bash
git clone --recursive https://github.com/VedSoni-dev/TalkrBot.git
cd TalkrBot
sudo apt install ros-humble-desktop ros-humble-navigation2 ros-humble-control-msgs ros-humble-trajectory-msgs
pip install google-generativeai ultralytics opencv-python websockets
colcon build
source install/setup.bash
cp .env.template .env      # add your GEMINI_API_KEY
source load_env.sh
```

## Run it without a robot

Each in its own sourced terminal:

```bash
ros2 run talkrbot_aac aac_node
ros2 run talkrbot_llm intent_refiner_node
ros2 run talkrbot_llm groot_planner_node
ros2 run talkrbot_nav mock_robot_node
```

Send a phrase and watch the plan come out:

```bash
ros2 topic echo /skill_plan
python3 test_ws_aac_node.py
```

## Status

A research prototype from summer 2025, not a finished robot.

- **Arm:** `skill_executor_node` sends fixed joint positions. There is no inverse kinematics, and grasp poses are a hand-written table.
- **Action results:** the executor calls `wait_for_result()` on the future from `send_goal_async()`, which rclpy futures don't provide. The Nav2 and arm paths need an async rewrite before they can run against real action servers.
- **Camera:** intrinsics are hard-coded (`fx = fy = 525`) instead of read from `CameraInfo`.
- **Perception:** each detection gets a new ID, so objects aren't tracked between frames.
- **Evaluation:** intent accuracy and latency haven't been measured.

## License

MIT
