# NIMO: Voice-Controlled AI Walking Robot and Smart-Home Assistant

**Interactive Devices Lab Final Project — Cornell Tech, Fall 2026**  
**Author:** Afroza Aktar  
**Professor:** Wendy Ju

NIMO is a physical AI companion robot built around an ESP32-S3. It listens to natural-language voice commands, communicates with the Xiaozhi AI service, answers through a speaker, shows status on a display, performs movements, and controls a household AC light through an MCP relay endpoint. The project combines conversational AI, embedded programming, wireless communication, servo motion, 3D-printed construction, and smart-home control in one interactive device.
The project began as a voice chatbot and was developed incrementally into a complete robot. 

<!-- I adapted and modified the C/C++ application code from the [Xiaozhi ESP32 project](https://github.com/78/xiaozhi-esp32) and the Wi-Fi setup code from [esp-wifi-connect](https://github.com/78/esp-wifi-connect). I added the NIMO identity, movement actions, display behavior, and MCP light-control behavior required for this project. -->

## 1. Project goals

The main goal was to make an AI interaction tangible. Instead of stopping at a spoken answer, NIMO can translate a request into a physical response:

- answer questions and carry on a voice conversation;
- walk, dance, wave, and stop when requested;
- display its current state;
- call an MCP tool to switch a household light;
- demonstrate how a conversational model can interact with physical hardware.

## 2. System overview

NIMO has two connected control layers. The main ESP32-S3 handles the microphone, speaker, display, Wi-Fi connection, AI conversation, and robot movement. A second ESP32 is used for the relay-control endpoint. Both boards connect to the same network. When the AI identifies a light-control request, the main board sends the corresponding MCP request to the relay controller, which changes the relay input state. The relay then switches the AC light circuit.

![Figure 1 — NIMO system architecture](images/fig01_system_architecture.png)

*Figure 1. System architecture showing the path from microphone input to AI interpretation, MCP tool selection, robot movement, and AC light control. Export the architecture diagram from the report and save it as `images/fig01_system_architecture.png`.*

### 2.1 Software flow

The user speaks to NIMO, the microphone supplies an audio stream, and the main ESP32 sends the interaction through Wi-Fi to the Xiaozhi service. The AI interprets the request and either produces a conversational response or selects an available tool. Movement requests become servo-control signals on the main board. A light request becomes an MCP message for the second ESP32, which drives the relay. NIMO then reports the result through speech, display feedback, or physical motion.

![Figure 2 — NIMO software flow](images/fig02_software_flowchart.png)

*Figure 2. Software flowchart showing voice capture, AI interpretation, movement-tool execution, and the separate relay-control path. Use the software flowchart from the report here.*

### 2.2 MCP interaction pattern

The project uses a tool-calling pattern. Natural language is converted into a structured action such as `walk_forward`, `dance`, `hand_wave`, `stop`, or a light on/off command. The action name and parameters are sent to the appropriate controller. This keeps conversation logic separate from hardware logic: the AI decides what action is needed, while the ESP32 code safely performs that action.

### 2.3 AC light control

The ESP32 does not directly power the household light. It sends a low-voltage control signal to the relay module. The relay provides the switching interface between the control electronics and the AC load. The AC conductors are connected only to the relay load terminals; the ESP32 is connected to the relay’s low-voltage control side. The relay circuit was tested with power disconnected before the AC light was attached. Any mains wiring must be enclosed, insulated, and completed or inspected by a qualified person.

![Figure 3 — Relay and AC-light schematic](images/fig03_relay_ac_schematic.png)

*Figure 3. Relay schematic showing the ESP32 control connection, relay power and ground, the relay input, and the AC light load terminals. Clearly label the low-voltage control side and the isolated AC side in the exported image.*

## 3. Hardware and physical construction

The robot enclosure was designed as a set of 3D-printed parts: a blue body, a blue head/display housing, black leg structures, and blue hand parts. Six servo motors provide the robot’s movement. The display, microphone, audio amplifier, speaker, battery/power path, and control boards are mounted inside or around the enclosure. The ESP32 is powered through USB-C during development; the servo and auxiliary power path is kept separate so motor current does not interfere with the board’s logic and audio operation.

![Figure 4 — 3D-printed robot parts](images/fig04_3d_printed_parts.jpg)

*Figure 4. 3D-printed parts used to assemble NIMO. Label the large blue enclosure as **body**, the blue right-side part as **head**, the blue left-side part as **hand**, and the black parts as **legs**.*

![Figure 5 — Electronics and six-servo wiring](images/fig05_electronics_schematic.png)

*Figure 5. Electronics schematic showing the ESP32, OLED display, INMP441 microphone, MAX98357A audio amplifier, power path, and six servos. Each servo receives a separate PWM signal and shares the appropriate power and ground rails.*

### Main hardware connections

| Subsystem | Function |
|---|---|
| ESP32-S3 | Main processing, Wi-Fi, AI communication, MCP tools, and servo signals |
| Second ESP32 | Relay-control endpoint for the household light |
| INMP441 | Digital microphone input |
| MAX98357A and speaker | Spoken output from NIMO |
| OLED display | Face/status feedback |
| Six servo motors | Walking, dancing, waving, and stop poses |
| Relay module | Electrically controlled AC-light switch |
| USB-C and auxiliary power path | Board power and separate motor/power delivery |

## 4. Build and implementation process

### Stage 1 — Voice and network operation

I first assembled the ESP32, microphone, speaker, amplifier, and display, then connected the board to the computer through USB-C. I prepared the project source, selected the ESP32-S3 target, configured the network and AI service settings, built the application, and uploaded it to the board using the ESP-IDF command-line workflow. After rebooting, I used the Wi-Fi setup process to connect NIMO to the available network and verified that it could receive speech and return an audible answer. This stage isolated voice and network behavior before adding the mechanical load.

### Stage 2 — Movement actions

I connected the six servos to their assigned PWM pins and shared power/ground rails, then tested each motor independently. After confirming the individual servo directions, I combined the signals into movement functions for walking, dancing, waving, and stopping. I modified the tool definitions so that a spoken movement request could call the correct action.

### Stage 3 — MCP relay endpoint

I prepared a second ESP32 as the relay controller and connected it to the same Wi-Fi network as the main board. I assigned the relay input to a GPIO and tested the relay on the low-voltage side first. I then connected one light through the relay’s common and normally-open/closed load terminals, verified the on/off state, and expanded the test to the complete AC-light setup. The main board’s MCP tool sends the light command to the second board, and the second board changes the relay state.

### Stage 4 — Complete integration

Finally, I combined voice conversation, display feedback, servo movement, and relay control. NIMO can now receive a spoken command, interpret it through Xiaozhi, call either a movement function or the remote light-control endpoint, and communicate the result through speech, screen feedback, and physical action.

## 5. Code archive and design patterns

The repository should preserve the complete source and the project structure needed to recreate NIMO. The code was written and organized around the following responsibilities:

```text
NIMO-project/
├── README.md
├── code/
│   ├── board_hardware/      # board initialization and GPIO definitions
│   ├── audio/               # microphone input, voice activity, and speaker output
│   ├── display/              # OLED status and expression updates
│   ├── movement_servos/     # six-servo PWM control and movement sequences
│   ├── mcp_tools/            # movement, status, and relay-control tools
│   ├── relay_controller/     # second-ESP32 relay endpoint
│   ├── wifi_setup/            # Wi-Fi provisioning and saved-network behavior
│   └── application/           # startup, state machine, and integration logic
├── images/                   # report figures and wiring photographs
└── videos/                   # local demonstration clips, if included
```

The final design uses several reusable patterns:

1. **State-machine pattern:** startup, connecting, idle, listening, speaking, and action states keep the robot behavior predictable.
2. **Tool/MCP pattern:** each physical ability is exposed as a named action with a clear purpose and parameters.
3. **Hardware abstraction:** movement, audio, display, Wi-Fi, and relay behavior are separated so each subsystem can be tested independently.
4. **Two-controller pattern:** the main conversational robot and the relay controller communicate over the network instead of mixing AC switching into the audio/motion board.
5. **Incremental integration:** voice was tested first, then movement, then the relay, and only then the complete system.


The full application is an ESP-IDF C/C++ project. It is uploaded from an ESP-IDF PowerShell environment rather than Arduino IDE. A complete source checkout must retain its project build files; the code archive above is organized to make each responsibility easy to locate and document.

## 6. Reproduction procedure

Start with the ESP32-S3 and the basic audio/display hardware connected. Place the modified application source in the ESP-IDF project, select the ESP32-S3 target, configure Wi-Fi and the AI service, build the project, and upload it through USB-C. Confirm that NIMO can listen and speak before connecting the servo load. Add and test the six servos one at a time, then verify the movement actions. Prepare the second ESP32 with the relay endpoint, connect both boards to the same Wi-Fi network, and test the relay without AC power. After checking the relay state and insulating the load wiring, connect the light and test the MCP command. Finish by running the complete voice, movement, and light-control demonstration.

Typical ESP-IDF commands are:

```powershell
idf.py set-target esp32s3
idf.py menuconfig
idf.py build
idf.py -p COM9 flash monitor
```

Replace `COM9` with the port shown by the computer. Keep the USB serial monitor closed before flashing so that the port is not already open.

## 7. Testing and evaluation

Testing was performed in stages: Wi-Fi connection and voice response, individual servo actions, relay state changes, one-light control, and complete integration. The final demonstration verified that NIMO could answer conversational questions, walk, dance, wave, stop, and switch the AC light through the MCP endpoint.

Voice recognition was less reliable in a crowded demonstration space because surrounding voices and room noise made it difficult for the microphone to isolate the speaker. For the clearest demonstration, I moved to a quieter/soundproof room and tested NIMO alone. Other limitations include dependence on Wi-Fi and an online AI service, servo sensitivity to power drops and mechanical friction, and the safety requirements of AC wiring.

## 8. Demonstration media

Add the media from the report and Drive folder using the following names. If the files are not stored in the repository, keep the external links below instead.

```text
images/
├── fig01_system_architecture.png
├── fig02_software_flowchart.png
├── fig03_relay_ac_schematic.png
├── fig04_3d_printed_parts.jpg
├── fig05_electronics_schematic.png
├── fig06_complete_nimo.jpg
├── fig07_crowded_demo.jpg
└── fig08_quiet_room_demo.jpg

videos/
└── nimo_complete_demo.mp4
```

### Complete project demonstration

[Watch the complete NIMO demonstration on Google Drive](https://drive.google.com/drive/folders/1XhlEQcRrUVLsRnV_1WmggUvMnI1CGXDZ)

The complete video should show NIMO listening, answering, moving, and controlling the light. Add it as `videos/nimo_complete_demo.mp4` if a local copy is included.


## 9. Project deliverables checklist

- [x] Project plan and system goal
- [x] Functioning interactive robot
- [x] Documentation of the design and build process
- [x] Archive structure for code, tools, and design patterns
- [x] Testing and limitations
- [ ] Add the final report figures to `images/`
- [ ] Add or link the complete testing video in `videos/` or the media section

## 10. Conclusion

NIMO demonstrates how an AI service can be connected to a physical, expressive device. The project moved from a basic voice chatbot to a walking robot that can speak, display feedback, perform gestures, and control a real household appliance. The staged development process made it possible to isolate network, audio, motion, and relay problems before combining them into the final interactive system.

