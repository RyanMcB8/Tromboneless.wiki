This page shows the state machine, data flow and sequence diagram for the MIDI subsystem.

# MIDI Component Diagram

![MIDI Component Diagram drawio](https://github.com/user-attachments/assets/1daf325c-41b3-4144-b77f-e1dd92545800)

# MIDI Coordinator State Machine

![MIDI State Diagram drawio](https://github.com/user-attachments/assets/0115d2ce-34ec-4d3e-9163-2d7b4aa61aaf)

# MIDI Sequence Diagram

This sequence diagram shows how hardware data-ready interrupts trigger the sensor I/O thread, which reads values over I2C, updates the appropriate mapper, and causes the MIDICoordinator to generate ordered MIDI messages via the MIDIMessageBuilder.

![MIDI Sequence Diagram drawio](https://github.com/user-attachments/assets/c36f641b-ba4c-4889-bacb-85f0e219c973)
