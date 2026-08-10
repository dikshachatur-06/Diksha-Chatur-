# Assignment 00 — Student Answer Sheet

## Student Information

| Field | Student Response |
|---|---|
| Full name | `[ Diksha Chatur]` |
| GitHub username | `[ dikshachatur-06]` |
| Class/college | `[ Shankarlal Khandelwal Art Science and Commerce college Akola ]` |
| Submission date | `[10-08-2026]` |

---

## Section A — Industrial Automation Fundamentals (15 marks)

### Q1. What is industrial automation? Explain it in 3–5 sentences. (5 marks)

`[Industrial Automation is the use of machines, computers, sensors, and control systems to perform industrial tasks automatically with less human effort. It helps industries increase production, improve accuracy, reduce errors, and save time. ]`

### Q2. State any four reasons industries use automation. (4 marks)

1. `[Manufacturing Industry – automated machines and robots for production.]`
2. `[Automobile Industry – automated assembly, welding, and painting.]`
3. `[Food & Beverage Industry – automated processing, packaging, and quality checking.]`
4. `[Pharmaceutical Industry – automated medicine production, filling, and packaging]`

### Q3. Give three examples of processes that can be automated using PLC and SCADA. (3 marks)

1. `[water treatment plant]`
2. `[ manufacturing /assembly line]`
3. `[boiler or heating system]`

### Q4. Complete the automation sequence. (3 marks)

```
_____Input _____  →  ___PLC_______  →  _____Output_____  →  ______SCADA monitoring ____
```

Explain the meaning of each stage:

`[Input: Sensors or switches collect information from the machine or process, such as temperature, pressure, or level.
PLC (Programmable Logic Controller): The PLC receives the input, processes it according to the programmed logic, and decides what action to take.
Output: The PLC sends commands to devices such as motors, pumps, valves, or alarms to perform the required action.
SCADA (Supervisory Control and Data Acquisition): SCADA monitors the process, displays data on a screen, and helps operators supervise and control the system.]`

---

## Section B — PLC Fundamentals and Working (25 marks)

### Q5. Expand PLC and explain why it is called an industrial computer. (5 marks)

`[ A PLC is called an industrial computer because it can receive input signals, process them according to a programmed logic, and control output devices such as motors, sensors, valves, and machines.]`

### Q6. Classify each device as a PLC input or PLC output. (5 marks)

| Device | Input or Output? |
|---|---|
| Push button | `[Input ]` |
| Proximity sensor | `[ input]` |
| Motor contactor | `[output ]` |
| Indicator lamp | `[ output]` |
| Temperature sensor | `[ input]` |

### Q7. Write the three main PLC working steps in the correct order. (6 marks)

1. `[Input – Sensors/switches send signals to the PLC. ]`
2. `[Processing – PLC’s CPU processes the program and input signals.]`
3. `[Output – PLC sends signals to control motors, lamps, valves, etc.]`

### Q8. What is a PLC scan cycle? Why must it repeat continuously? (5 marks)

`[ Input Scan – Reads the status of sensors and switches.
Program Scan – Executes the PLC program/logic.
Output Scan – Updates outputs such as motors, lamps, and valves.
Housekeeping – Performs communication and other internal tasks.]`

### Q9. Identify the PLC section responsible for each function. (4 marks)

| Function | PLC Section |
|---|---|
| Executes the user program | `[ CPU]` |
| Stores the program and data | `[Memory]` |
| Reads field-device signals | `[ input module]` |
| Controls external devices | `[ output model]` |

---

## Section C — SCADA Fundamentals (20 marks)

### Q10. Expand SCADA and explain its purpose. (5 marks)

`[SCADA stands for Supervisory Control and Data Acquisition.
Purpose: SCADA is used to monitor, collect data, and supervise/control industrial processes. It receives data from PLCs and sensors, displays it to operators, and provides alerts when problems occur. ]`

### Q11. State five important functions of a SCADA system. (5 marks)

1. `[Data Acquisition – Collects data from sensors and PLCs. ]`
2. `[ Monitoring – Displays the status of machines and processes.]`
3. `[ Supervisory Control – Allows operators to control industrial equipment.]`
4. `[Data Logging/Storage – Stores process data for future analysis. ]`
5. `[Alarm Management – Detects abnormal conditions and alerts the operator. ]`

### Q12. Why is SCADA described as the “eyes” of an automation system? (4 marks)

`[SCADA is called the “eye of the automation system” because it monitors the entire industrial process and shows real-time information to the operator.
It: Monitors machines and processes.
 Displays data from PLCs and sensors.
 Shows alarms when something goes wrong.
 Helps operators supervise and control the process. ]`

### Q13. Name four industries or services where SCADA can be used. (4 marks)

1. `[Power and electricity systems  ]`
2. `[ water supply and treatment]`
3. `[ oil and gas industry]`
4. `[ manufacturing industries]`

### Q14. What is the difference between monitoring and controlling? (2 marks)

`[ Monitoring means observing and checking the status of a machine or process.
Controlling means taking action to start, stop, or change the operation of a machine or process.]`

---

## Section D — PLC, HMI and SCADA Relationship (15 marks)

### Q15. Complete the comparison table. (9 marks)

| System | Main purpose | Typical user/location | Example task |
|---|---|---|---|
| PLC | `[control machine sir process ]` | `[ control panels and machine area]` | [starters top motor]
| HMI | `[ display information and allows operator control]` | `[ operator station and machine panel]` | `[ set motor speed]` |
| SCADA | `[ Supervises, monitors and collects data]` | `[Control room ]` | `[Monitor the whole plant and show alarms ]` |

### Q16. Explain how information travels from a field sensor to a SCADA screen. (6 marks)

`[Field Sensor – The sensor detects a physical value such as temperature, pressure, or level.
Input Module – The sensor signal is received and converted into a form the PLC can understand.
PLC – The PLC processes the input data according to its program.
Communication Network – The processed data is sent from the PLC to the SCADA system.
SCADA Server/Computer – SCADA receives and stores the data.
SCADA Screen (HMI) – The data is displayed as values, graphs, or alarms for the operator. ]`

---

## Section E — Industrial Application Challenge (15 marks)

### Scenario: Automatic Water Tank

A tank must fill automatically. A low-level sensor detects when water is low, and a high-level sensor detects when the tank is full. A pump supplies water. The operator should see the tank and pump status on a monitoring screen.

### Q17. Identify the PLC inputs and output. (3 marks)

- Inputs: `[Push buttons, switches, proximity sensors, temperature sensors. ]`
- Output: `[ Motors, lamps, valves, buzzers.]`

### Q18. Write the required control behaviour in plain language. (4 marks)

`[ When the Start button is pressed, the motor turns ON.
When the Stop button is pressed, the motor turns OFF.
If a fault or emergency condition occurs, the motor stops immediately.
The motor can start again only when the fault is cleared and the Start button is pressed.]`

### Q19. State four items that should be visible on the SCADA/HMI screen. (4 marks)

1. `[Process status – Shows whether the machine/process is ON or OFF. ]`
2. `[Sensor readings – Displays values such as temperature, pressure, level, or flow. ]`
3. `[Alarms and warnings – Shows faults, abnormal conditions, or safety alerts. ]`
4. `[ Control buttons – Allows the operator to start, stop, or control the process.]`

### Q20. Suggest one alarm and one value/event that should be recorded. (4 marks)

- Alarm: `[High temperature alarm when temperature exceeds the safe limit ]`
- Recorded value/event: `[Temperature reading and the time when the alarm occurred ]`

---

## Submission Checklist

- [ ] I entered my student information.
- [ ] I answered Questions 1–20.
- [ ] I used my own words.
- [ ] I checked spellings and technical terms.
- [ ] I completed `student-work/reflection.md`.
- [ ] I made at least three meaningful commits.
- [ ] I checked the Actions result.
- [ ] I submitted my repository link to Prof. Dattaraj Vidyasagar.
