# Handshake Arm Control

Standalone arm control for handshake_server. Replaces xr_teleoperate imports.

## Contents

- **arm_control.py** – `G1_29_ArmController` (motion_mode=True, rt/arm_sdk)
- **arm_ik.py** – `G1_29_ArmIK` (inverse kinematics for left-arm x,y,z)
- **arm_ops.py** – `move_left_arm_to_position`, `move_left_arm_to_home`
- **weighted_moving_filter.py** – filter for IK smoothness
- **grasp_on_palm_trigger.py** – palm-triggered grasp (Inspire Hand)
- **inspire_sdkpy/** – Inspire Hand SDK (Modbus + DDS); copied from inspire_hand_ws

## Dependencies

- unitree_sdk2py
- pinocchio, casadi (for IK)
- numpy
- pymodbus, cyclonedds (for Inspire Hand / grasp_on_palm_trigger)

## Assets

- **URDF**: `handshake/assets/g1/g1_body29_hand14.urdf` (copied from xr_teleoperate)
- **arm_joints.json**: right-arm default pose (in handshake/)

## Run

From `teleoperate/`: `python handshake/handshake_server.py`
