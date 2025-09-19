# Interface Descriptions

This is supposed to be a shorthand version of the wiki that simplifies editing and implementing new features for Wings. Interfaces are sections of the codebase where you mostly make your isolated files and then add 1-2 lines of code to “interface” with the rest of the ground station codebase.

## Display Components
Display components are implemented in 3 parts:
- The display component itself
- The settings modal that will be used to edit the display component
- The display struct

These three parts are all connected by the `display_registry` for ease of use.

### Display Registry
At the bottom of the `src/core/display_registry.ts` file, all important elements for a display type are added to a Map structure that uses a “Type string” as a key and returns a `DisplayTypeDefinition` as a result. Both Display `TypeDefinitions` and `DisplayStructs` contain their TypeString, this means that if you have access to one of those somewhere else in the codebase (or even just know what type you want), you can use the string with the `displayRegistry` map to get access to the JSX elements related to that type.

For example, in the DisplayTab, the code iterates through an array of display structs and stores them in the variable *display*.

```{TypeScript}
const typeDef = displayRegistry.get(display.type)!;
const DisplayComponent = typeDef?.displayComponent;
```

In the code above, we retrieve the type string with `display.type` and then and then pass it into `isplayRegistry` to get the full type definition. We then access the JSX `displayComponent` of the `typeDef`, which can be displayed on the screen.

### Displays Store
Inside 
`displaySettingsScreen.tsx` there is a SolidJS store named “displays” (pictured below)

<img alt="Screenshot of some code" src="https://github.com/user-attachments/assets/c5955b3b-1b64-4655-8a36-3c0474413b8f" />

Displays contain all instances of display structs in use by the ground station, as of writing it is also saved persistently using a Tauri plugin (also confusingly named store).

Every time the user makes a new graph, the only piece of data that needs to be changed is that a new display struct should be added to this list. Both the display `SettingsScreen` and the `DisplaySettingsTab` then use the registry to get access to the JSX elements when they need them.

### Implementation

### Settings Modal/Display Struct
Counterintuitively, it is more straightforward to start with the settings modal of the display type. You can start a new file in the Modals folder or copy the pre-existing `TemplateModal` to make yours.

Each Settings modal contains both the display struct and the settings modal for that type. To make the display struct, simply make a class that inherits from the display struct, and to make a settings modal, make a function that copies the function signature of the Settings Template modal.

The modal JSX element should allow the user to edit all parts of the DisplayStruct, such as what fields are being used by the modal.

It should also implement the ability to remove the DisplayStruct from the displays Store.

### Display Component

The display component should be a JSX element of whatever graph or indicator is displayed on the screen. This will be stored in the components folder. You can look at `TemplateDisplayComponent` to see an example component with some of the most common features.

To access packets that the ground station has received, use “undecimatedPackets” and “ParsedPackets” from buffer.ts. The key for these two records are packet IDs, they will then return an array of packets of that type. ParsedPackets returns an array with a capped size (Sampling from the packets already received), while undecimatedPackets returns all packets that have been received since startup.

You will want to only update your display when new packets have been received, to do this you should use the createEffect() function and watch the parsedPacketCount accessor after that you can then run code to access the buffers afterward.

## Communications Devices

The communications devices in this codebase are implemented using two main interfaces: adapters and parsers. Adapters handle the physical connection to a communications device, like a serial port or a USB device, while parsers translate the raw data from that device into usable packets.

### Adapters

All adapters must implement the `CommsIF` trait in `communication_manager.rs`. Each adapter is responsible for handling the physical connection to a specific type of communications device. For example, `SerialPortAdapter` connects to serial ports and `AimAdapter` connects to a specific HID device.


| Name | Method |
|--- | ---|
| `new()` | Creates a new instance of the adapter. |
| `init_device()` | Initializes the connection to the physical device.|
| `write_port()` | Writes raw data to the physical device. |
| `is_init()` | Returns a boolean indicating whether the device is initialized. |
| `set_id()` | Sets a unique ID for the adapter instance. |
| `get_id()` | Retrieves the unique ID of the adapter. |
| `get_type()` | Returns a string representing the type of device (e.g., "SerialPort", "AimXtra"). |
| `get_device_raw_data()` | Reads raw byte data from the device and appends it to a `data_vector`. |
| `parse_device_data()` | Passes the raw data to the device's corresponding parser to convert it into usable `Packet` objects. |

### Parsers

The parsers are responsible for taking the raw byte data received from an adapter and turning it into a structured `Packet`. Each adapter is associated with a specific parser. For example, `SerialPortAdapter` uses `SerialPacketParser` and `AimAdapter` uses `AimParser`.

A parser's main job is to identify and extract complete, valid packets from the stream of raw data. This often involves looking for specific start and end sequences, calculating checksums, and handling any protocol-specific details to ensure the data is correctly interpreted.

For example, `SerialPacketParser` takes raw data and "pushes" it to its internal buffer before parsing it, while `AimParser` directly parses a complete "transmission" that is read from the HID device.