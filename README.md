# eSim PCB design projects

This collection covers power management, analog circuits, environmental monitoring and embedded interfaces. Each row links to the editable schematic and board layout.

| Project | Schematic | Board | Documentation |
|---|---|---|---|
| Battery low-voltage cutoff | [Schematic](esim.kicad_sch) | [Layout](esim.kicad_pcb) | [Notes](Battery.md) |
| Power supply board | [Schematic](PowerSuplyBoardDem.kicad_sch) | [Layout](PowerSuplyBoardDem.kicad_pcb) | — |
| Traffic light | [Schematic](trafficlight.kicad_sch) | [Layout](trafficlight.kicad_pcb) | [Report](Traffic_Light_PCB_Submission_Report.pdf) |
| LM555 astable multivibrator | [Schematic](LM555/LM555.kicad_sch) | [Layout](LM555/LM555.kicad_pcb) | [Report](LM555_Astable_Multivibrator_College_Project_Report%20Arbaz%20khan.pdf) |
| LM386 microphone amplifier | [Schematic](LM386-Based_Microphone_Audio_Amplifier/LM386-Based_Microphone_Audio_Amplifier.kicad_sch) | [Layout](LM386-Based_Microphone_Audio_Amplifier/LM386-Based_Microphone_Audio_Amplifier.kicad_pcb) | [Report](LM386-Based_Microphone_Audio_Amplifier/Task7_PCB_Design_eSim_Report.pdf) |
| Lock-in amplifier | [Schematic](LockInAmplifier_PCB/LockInAmplifier_PCB.kicad_sch) | [Layout](LockInAmplifier_PCB/LockInAmplifier_PCB.kicad_pcb) | [Report](LockInAmplifier_PCB/abstract_SYNOPSIS_LOGIC_AMP_PCB.pdf) |
| STM32 environment monitor | [Schematic](STM32-Env-Monitor-PCB/STM32_Env_Monitor.kicad_sch) | [Layout](STM32-Env-Monitor-PCB/STM32_Env_Monitor.kicad_pcb) | [Notes](STM32-Env-Monitor-PCB/README.md) |
| ATmega328P environment monitor | [Schematic](fosee/fosee.kicad_sch) | [Layout](fosee/fosee.kicad_pcb) | [Notes](fosee/README.md) |
| SpectraSense | [Schematic](SpectraSensesub/SpectraSensesub.kicad_sch) | [Layout](SpectraSensesub/SpectraSensesub.kicad_pcb) | [Report](SpectraSense_Task7_PCB_Design_Report.pdf) |
| TriComm USB adapter | [Schematic](TriComm%20Adapter/TriComm_Adapter_New.kicad_sch) | [Layout](TriComm%20Adapter/TriComm_Adapter_New.kicad_pcb) | [Notes](Documentation/README.md) |
| Line follower and object detector | [Schematic](Smart_Line_Follower_Object_Detector_PCB/02_KiCad_Project/Smart_Line_Follower_KiCad/Smart_Line_Follower_KiCad.kicad_sch) | [Layout](Smart_Line_Follower_Object_Detector_PCB/02_KiCad_Project/Smart_Line_Follower_KiCad/Smart_Line_Follower_KiCad.kicad_pcb) | [Notes](Smart_Line_Follower_Object_Detector_PCB/README.md) |

## Open a design

1. Clone the repository so the local libraries and hierarchical schematic sheets stay together.
2. Open the matching `.kicad_pro` file in KiCad or use the linked schematic and board directly. For eSim, import the corresponding `.proj` where included.
3. Check project library paths. Some external symbols, simulation libraries and 3D models require local installation or reassignment.
4. Run ERC and DRC on the selected design before exporting Gerber and drill files. The included reports document earlier checks.

The root directory also includes LM555 layout variants. The [line follower BOM](Smart_Line_Follower_Object_Detector_PCB/03_BOM/Smart_Line_Follower_BOM.csv) lists the parts for that design.

## Credits

This curated snapshot preserves the original project reports and design credits. Contributors listed in the source Git history include

Akshaya Ridhi, BrajBhushan-Sah, Ganguli-07, MOHNISH SATHIAMURTHY, Manash1234-bit, Pareshpatil97, Prachi Tomar, Pushkar Padghan, Santhosh C, Sumanto Kar, akash2042goyal, apoorvashiiii, arbazkhan252628-oss, chandanakrishna515, johann-jp, sinjinib167, sudeeprajawat123-bit.

[Included GPL license](LICENSE)
