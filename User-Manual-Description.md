# User Manual/Description

## Title Page

Upon opening Wings, the user should see the Title Page with a link to credits as well as the UMN Rocket Team website. The user has the ability to create a new flight from scratch, or load a saved setup from a JSON file.

<img alt="WINGS home page screenshot" src="https://github.com/user-attachments/assets/30d1b748-92f3-4d5f-b724-ae9e34afe3e5" />

Please note that there is a light and dark mode toggle in the top right, which can be switched to better viewing. This is present in all WINGS Tabs.


## Tab View
After opening a new flight the user is presented with a tab view:

<img alt="Screenshot of empty WINGS display settings tab" src="https://github.com/user-attachments/assets/f56f3fe1-e694-4ff6-9bcf-5dd8e221f21a" />

The three buttons on the top left allows the user to switch through tabs freely. Switching between tabs has no effect on the ground station.

## Flight Setup
Flight setup can be done however the user wishes, but is recommended to be done in this order:

1. Open or create a new config (on the title screen)
2. Add or remove custom packet types from the config
3. Identify radio types in use
4. Set up graphs/display
5. (save graphs and radios to a config for later use)
6. Connect radios (at the launch site)
7. View flight on display

### (1) Open or Create a New Config
To create a new flight setup, on the title page click `Create New Flight`. To load an existing setup, on the title page click `Load Saved Displays Setup`. You will be prompted to select a JSON file on your local machine. This JSON file must contain valid display and flexview objects.

### (2) Add or Remove Custom Packet Types From the Config
Currently, this feature is disabled but will be re-enabled once the config changes have been made (if you need to make config changes use an older version of Wings or reach out to the devs).

### (3) Identifying Radio Types in Use
To set up a flight the user will first want to navigate to the communications tab. This is the tab that controls everything related to the radio hardware. It’s recommended to start setting up this tab first because it will let the system know which radios it will be getting data from, and let it do security checks on your config (i.e. make sure your config isn't breaking something by modding Aim-Xtra packets).

<img alt="Screenshot of Communications tab in WINGS" src="https://github.com/user-attachments/assets/2119b496-398b-4262-9eed-e59b768558ba" />

In the left column, click `add _____` buttons to add different inputs.
- `addPaths`
Used to add raw data files from the UFC or Altus Metrum flight computer (will eventually be replaced to take CSV files instead)
- `add serialPort`
Used to connect to any device that communicates through A Serial, or virtual serial port. The most common use case is to connect to a RFD900x via an FTDI USB to serial wire, this is how WINGS communicates with the UFC. Something similar was done with a teensy and Lora module for the Leep mini during the 2024 high alt flight.
- `add altusMetrum Product`
Used to communicate with a Teledongle, (Which will sometimes fail to show up as a device that you can connect to, more on this in the connect radios section)
- `add AimXtra`
Used to communicate with an AimXtra over USB

<img alt="Communcations tab with different data inputs selected" src="https://github.com/user-attachments/assets/3397ceef-5c96-40eb-b981-731447812ad3" />

The central column on the communications tab is used for sending out communications over serial. This is a developer debugging feature and doesn't see much use. The column on the right is an indicator of when packets have been received, this will be discussed in more detail in the “connecting radios” section.

### (4) Setting up graphs/display
To set up the display, switch to the settings tab. The buttons in the top left corner add new elements to the bottom right (fill in left to right first, top-down second, in the same way, you would write in a book)

<img alt="Screenshot 2025-08-18 183500" src="https://github.com/user-attachments/assets/ece8922a-9f93-42af-a766-43991b45dc2b" />

The `- Div` and `| Div` buttons allow for higher customization of display positioning. Play around with these buttons until your displays setup is as you see fit.

The left side of the settings tab is a control panel to modify the display. Each of these (Graph 1, Readout 2, Indicator 3, Rocket 4) are indicators that are represented in the display tab. See how they align with the display tab below:

<img alt="Screenshot 2025-08-18 183606" src="https://github.com/user-attachments/assets/a5cdf5be-372b-48a9-87cb-2d6c42eaa1ee" />


Clicking on the gear icon of a display component on the settings tab will open a modal in the center of the screen:
<img alt="Screenshot of a settings modal" src="https://github.com/user-attachments/assets/00876638-d491-48a0-a321-b495b5ce9768" />

Each type has its own settings, mostly consisting of which data will be displayed when the component is on the display tab.

### (5) Saving Config For Later Use

The display setup from your last session should automatically save and load on startup of WINGS. Click `Remove All Displays` to clear your setup.

By clicking `Save Display Setup` in the bottom right corner of the Settings tab, you can save your currently configured displays setup for later reuse. You will be prompted with a window popup of your local file explorer where you can choose where to save your displays setup and what to name your file. Display setups save as a JSON file, and can be reused by navigating to the title page and clicking `Load Saved Displays Setup`. Make sure not to alter this JSON file manually, to avoid bugs when running the application.

### (6) Connecting Radios at the Launch Site

To connect a radio module, simply plug it into your machine, and it will appear as an option in the dropdown on the Communications menu.

### (7) View Flight on Display

Navigate to the Display tab to view your displays with live data. Feel free to modify your display setup as need be as data is received.
