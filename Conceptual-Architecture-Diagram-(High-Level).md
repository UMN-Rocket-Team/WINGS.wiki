# Conceptual Architecture Diagram (High Level)

![wings-full-stack](https://github.com/user-attachments/assets/40b2576c-d700-4c77-8ba1-3d1d153fbb79)

- **RFD900**: Radio sending raw bytes to ground station. Not necessarily always an RFD900 specifically.
- **Port connection**: Radio connects to USB port, WINGS adapters handle physical connection to specifics comms device
- **Packet Parsing**: Takes in raw packets and parses them, sends them to front end
- **Packet Structure Manager**: Contains structure of all packets WINGS will be dealing with. Aids packet parser and sends each packet structure to the front end.
- **Graphs Screen**: Displays graphs and other displays using incoming data from packet parser.
- **Packet Screen**: Displays packet structures on front-end using information from the PS manager.

