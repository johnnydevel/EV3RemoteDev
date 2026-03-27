An advanced Android application designed to control LEGO Mindstorms EV3 robots using external Gamepads (Xbox, PlayStation, or generic HID controllers) via Bluetooth.

⚠️ DISCLAIMERS & WARNINGS
PLEASE READ BEFORE USE:
1.

Hardware Risk: This app includes a "Raw Console" mode. Sending manual Hex commands to your EV3 can bypass firmware safety checks. We are not responsible for "bricked" EV3 bricks or burned-out motors caused by improper raw command usage.

2.

Safety: Always ensure your robot is on a raised stand or in an open area when first testing controls to prevent it from driving off tables or hitting obstacles.

3.

Experimental: This is a development tool. Connection stability may vary based on your Android device's Bluetooth hardware.
✨ Features
•
Gamepad Support: Full integration for joysticks and triggers (uses AXIS_X, AXIS_Y, GAS, and BRAKE).
•
Natural Drive Curves: Implements a squared sensitivity curve for precise low-speed maneuvering.
•
Profile System: Save different motor configurations and sensitivity settings for different robot builds.
•
Immersive UI: Edge-to-edge Compose UI with automatic system bar hiding and "Keep Screen On" support.
•
Raw Debugging: A dedicated terminal for sending direct Byte commands to the EV3 (Locked behind safety warnings).


🚀 How to Use

1. Requirements
•

LEGO Mindstorms EV3 (Firmware must have Bluetooth enabled).
•

Android Device (Android 8.0 or higher recommended).
•

Gamepad (Bluetooth or USB-OTG).

2. Setup Procedure
1.

Pair Gamepad: Pair your controller to your Android phone via the system Bluetooth settings.
2.
Launch App: Open EV3 Remote Dev.
3.
Connect EV3:
◦
Click the "Select EV3" button (opens EV3SelectionActivity).
◦
Pick your EV3 from the list of paired devices.
◦
The status should change to ONLINE ✅.
4.
Configure Ports: Go to settings and ensure your drive motors match the ports in the app (default is Left: Port A, Right: Port B).
3. Controls
•
Left Stick (Y-Axis): Forward / Backward.
•
Left Stick (X-Axis): Steering (Differential).
•
Triggers: Use R2/RT for forward gas and L2/LT for reverse for "Racing Style" control.
🛠 Advanced: Raw Console Mode
To activate the Raw Console, tap the terminal icon in the top right of the device card.
•
Warning 1: You must acknowledge the danger.
•
Warning 2: You must confirm you are an advanced user. Once active, you can send Hex strings directly to the EV3 mailbox or motor output buffer.
📂 Project Structure
•
MainActivity.kt: Handles the UI, Gamepad input events, and control logic.
•
BluetoothService.kt: Manages the RFCOMM socket connection and EV3 Byte-code protocol.
•
EV3SelectionActivity.kt: Handles device discovery and pairing.
•
EV3Prefs: SharedPreferences storage for motor ports, sensitivity, and dark mode.
📜 License
This project is for educational and development purposes. Please check the LICENSE file for more details
