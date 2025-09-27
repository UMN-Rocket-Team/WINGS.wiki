# Conceptual Architecture Diagram (High Level)

![wings-full-stack-diagram](https://github.com/user-attachments/assets/6a8f634b-794d-465a-a4ee-996183e98006)

- **RFD900**: Radio sending raw bytes to ground station. Not necessarily always an RFD900 specifically.
- **Port connection**: Radio connects to USB port, WINGS adapters handle physical connection to specifics comms device
- **Packet Parsing**: Takes in raw packets and parses them, sends them to front end
- **Packet Structure Manager**: Contains structure of all packets WINGS will be dealing with. Aids packet parser and sends each packet structure to the front end.
- **Graphs screen**: Displays graphs and other displays using incoming data from packet parser. Logs data to output file.
