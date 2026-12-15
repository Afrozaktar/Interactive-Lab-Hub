# NIMO: Voice-Controlled AI Walking Robot and Smart-Home Assistant

**Interactive Devices Lab Final Project — Cornell Tech, Fall 2026**  
**Author:** Afroza Aktar  
**Professor:** Wendy Ju

<img width="883" height="662" alt="image" src="https://github.com/user-attachments/assets/7f68cdc0-3bd9-4bd3-a274-26c1cbed500a" />

NIMO is a physical AI companion robot built around an ESP32-S3. It listens to natural-language voice commands, communicates with the Xiaozhi AI service, answers through a speaker, shows status on a display, performs movements, and controls a household AC light through an MCP relay endpoint. The project combines conversational AI, embedded programming, wireless communication, servo motion, 3D-printed construction, and smart-home control in one interactive device.
The project began as a voice chatbot and was developed incrementally into a complete robot. 


## 1. Project goals

The main goal was to make an AI interaction tangible. Instead of stopping at a spoken answer, NIMO can translate a request into a physical response:

- answer questions and carry on a voice conversation;
- walk, dance, wave, and stop when requested;
- display its current state;
- call an MCP tool to switch a household light;
- demonstrate how a conversational model can interact with physical hardware.

## 2. System overview

NIMO has two connected control layers. The main ESP32-S3 handles the microphone, speaker, display, Wi-Fi connection, AI conversation, and robot movement. A second ESP32 is used for the relay-control endpoint. Both boards connect to the same network. When the AI identifies a light-control request, the main board sends the corresponding MCP request to the relay controller, which changes the relay input state. The relay then switches the AC light circuit.

<img width="975" height="627" alt="image" src="https://github.com/user-attachments/assets/41e3cf62-2b0f-438a-bcdd-81202700584c" />


*Figure 1. System architecture showing the path from microphone input to AI interpretation, MCP tool selection, robot movement, and AC light control.*

### 2.1 Software flow

The user speaks to NIMO, the microphone supplies an audio stream, and the main ESP32 sends the interaction through Wi-Fi to the Xiaozhi service. The AI interprets the request and either produces a conversational response or selects an available tool. Movement requests become servo-control signals on the main board. A light request becomes an MCP message for the second ESP32, which drives the relay. NIMO then reports the result through speech, display feedback, or physical motion.

<img width="823" height="764" alt="image" src="https://github.com/user-attachments/assets/80ffe7c7-c9ba-459b-9471-51979746597e" />


*Figure 2. Software flowchart showing voice capture, AI interpretation, movement-tool execution, and the separate relay-control path.*

### 2.2 MCP interaction pattern

The project uses a tool-calling pattern. Natural language is converted into a structured action such as `walk_forward`, `dance`, `hand_wave`, `stop`, or a light on/off command. The action name and parameters are sent to the appropriate controller. This keeps conversation logic separate from hardware logic: the AI decides what action is needed, while the ESP32 code safely performs that action.

### 2.3 AC light control

The ESP32 does not directly power the household light. It sends a low-voltage control signal to the relay module. The relay provides the switching interface between the control electronics and the AC load. The AC conductors are connected only to the relay load terminals; the ESP32 is connected to the relay’s low-voltage control side. The relay circuit was tested with power disconnected before the AC light was attached. Any mains wiring must be enclosed, insulated, and completed or inspected by a qualified person.

<img width="975" height="498" alt="image" src="https://github.com/user-attachments/assets/ac44e325-00cd-454d-9d4e-0a0766e00db3" />


*Figure 3. Relay schematic showing the ESP32 control connection, relay power and ground, the relay input, and the AC light load terminals.*

## 3. Hardware and physical construction

The robot enclosure was designed as a set of 3D-printed parts: a blue body, a blue head/display housing, black leg structures, and blue hand parts. Six servo motors provide the robot’s movement. The display, microphone, audio amplifier, speaker, battery/power path, and control boards are mounted inside or around the enclosure. The ESP32 is powered through USB-C during development; the servo and auxiliary power path is kept separate so motor current does not interfere with the board’s logic and audio operation.

<img width="975" height="674" alt="image" src="https://github.com/user-attachments/assets/0814e465-6bf9-4aed-a87e-d7fb05d5b3fa" />


*Figure 4. 3D-printed parts used to assemble NIMO. Label the large blue enclosure as **body**, the blue right-side part as **head**, the blue left-side part as **hand**, and the black parts as **legs**.*

<img width="975" height="650" alt="image" src="https://github.com/user-attachments/assets/c9d1ccc8-2480-4f8a-ac37-e3802dd74653" />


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

I first assembled the ESP32, microphone, speaker, amplifier, and display, then connected the board to the computer through USB-C. I prepared the project source, selected the ESP32-S3 target, configured the network and AI service settings, built the application, and uploaded it to the board using the ESP-IDF command-line workflow. After rebooting, I used the Wi-Fi setup process to connect NIMO to the available network and verified that it could receive speech and return an audible answer. This stage isolated voice and network behavior before adding the mechanical load. The Google Drive link documents the first working stage, which focused on making NIMO function as an AI conversational device.

*The link of video*

https://drive.google.com/file/d/1UGO2k7K3wTsmMcZ4var2qsUk_TLM23eh/view?usp=sharing

<br>

<img width="709" height="614" alt="image" src="https://github.com/user-attachments/assets/1e60db9c-990e-4769-895a-32dd37012351" />

Figure 6. NIMO during the first stage, showing the AI chatbot working before movement and appliance-control features were added


### Stage 2 — Movement actions

I connected the six servos to their assigned PWM pins and shared power/ground rails, then tested each motor independently. After confirming the individual servo directions, I combined the signals into movement functions for walking, dancing, waving, and stopping. I modified the tool definitions so that a spoken movement request could call the correct action. Google drive link showing Servo testing sequence showing an unsuccessful movement or mechanical failure followed by a corrected and successful movement. 

*Servo testing video link*

https://drive.google.com/file/d/1JZTH_yTk6HgAV4FBX03j8pQRPzxgkexO/view?usp=drive_link


### Stage 3 — MCP relay endpoint

I prepared a second ESP32 as the relay controller and connected it to the same Wi-Fi network as the main board. I assigned the relay input to a GPIO and tested the relay on the low-voltage side first. I then connected one light through the relay’s common and normally-open/closed load terminals, verified the on/off state, and expanded the test to the complete AC-light setup. The main board’s MCP tool sends the light command to the second board, and the second board changes the relay state.   Video Shows expanded appliance control test showing the light testing.

<br>
*Video Link Below*

https://drive.google.com/file/d/1lVmLCJkpbc34dthKRYFVepodHlOvppDJ/view?usp=sharing


<br>

<img width="865" height="532" alt="image" src="https://github.com/user-attachments/assets/bde406bf-8e3c-4dd0-b989-276c8266ecba" />

Figure 8. Shows Relay Circuit which control the AC light


### Stage 4 — Complete integration

Finally, I combined voice conversation, display feedback, servo movement, and relay control. NIMO can now receive a spoken command, interpret it through Xiaozhi, call either a movement function or the remote light-control endpoint, and communicate the result through speech, screen feedback, and physical action.The user could speak to NIMO naturally instead of selecting a button or running a separate script for each action. This integration was the main design challenge because every subsystem had to operate together without causing power, timing, audio, or network failures.

<br>
<img width="500" height="364" alt="image" src="https://github.com/user-attachments/assets/53dca68c-14df-447b-ab5c-2675feb5b75e" />

*Figure 10. Fully assembled NIMO showing the robot body, display, audio components, servo mechanisms, wiring, and relay control system with light on and off.*

*Video link*

https://drive.google.com/file/d/1jQsr8DEDHo4uTuEN_DqZ9hzEbc9G2yVU/view?usp=sharing

<br>

The video below demonstrates the complete NIMO robot working as an integrated system. It shows NIMO responding to voice commands through the AI chatbot, answering questions through the speaker, displaying interaction feedback, performing movements such as walking, dancing, and waving, and controlling the household light through the MCP relay connection. The video demonstrates the complete interaction from spoken command to AI interpretation, robot movement, and real-world light control.


## 5. Code and design patterns

The repository preserves the complete source, 3d printing file and the project structure needed to recreate NIMO. 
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

## 10. Conclusion

NIMO demonstrates how an AI service can be connected to a physical, expressive device. The project moved from a basic voice chatbot to a walking robot that can speak, display feedback, perform gestures, and control a real household appliance. The staged development process made it possible to isolate network, audio, motion, and relay problems before combining them into the final interactive system.






## 9. Project deliverables checklist

- [x] Project plan and system goal
- [x] Functioning interactive robot
- [x] Documentation of the design and build process
- [x] Archive structure for code, tools, and design patterns
- [x] Testing and limitations
- [ ] Add the final report figures to `images/`
- [ ] Add or link the complete testing video in `videos/` or the media section



