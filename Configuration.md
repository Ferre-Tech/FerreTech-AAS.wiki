Once you have everything on the avatar and OSCGB set up to route OSC to the configured port you can either use the config tool or launch the system and swap into an avatar you want to set up.

### _**Warning:**_ 
**This config system presently does not work with Mac or Linux due to not knowing where the output file from VRChat is located. If anyone has any information on this please start an issue with the location and I can add it**

## Config tool

If you are using the config tool to set up an avatar, the avatar must already have been used once while on the system. This creates a OSC JSON file from VRChat.

You can generate a config by entering the avatar blueprint ID attached in unity or acquired from the website. Once entered a config file will be generated with the avatar name in **%APPDATA%/Roaming/FerreTech/Avatars** on Windows or **~/Documents/FerreTech/Avatars** on Mac/Linux

## Config file template:

This also exists in the FerreTech/Avatars folder if you wanted/needed to configure it manually

```
avtr_abc12345-1234-5678-abcd-abcdef1234567

name=TEMPLATE

#Sets the value all multipliers start at
base_arousal_increase=0.2
#How quickly arousal goes down after not being touched
arousal_decay=0.001
#How long since the last touch before arousal decay begins. First value is below 1.0, second is after 1.0. Separate values with a comma
touch_timeout=45,90

#Supports up to 2 arousal parameters separated by commas. start value of the first is always 0 - 1.0, start value of the second will be configurable in future
split_arousal=False
split_param_start=1.0
arousal_parameters=erect, aroused

#VRC parameter name, sometimes needs to be the VRCFury active parameter name (Available from OSCGB in avatar debug)
Parameters:
pre=example_param
pre_start=1.5
sps=example_param
sps_start=0.8
erect=example_param
aroused=example_param
throb=example_param
throb_start=1.5

#If you want different increases of arousal per plug/socket/touch zone then add its name below with its multiplier (0.0-1.0)
#The name below must match the name used in the OSC listener message

Balls_Touched=0.1
Knot=1

#OSC listener messages - One per line, separate the ID from the message with a comma
#These can be retrieved from the OSCGB debug menu. These are the touch zones or penetrators you want this system to watch
#OSC Message types: 1 - Velocity/Plugs, 3 - Touchzones, 6 - Holes/Sockets, 7 - Rings

/avatar/parameters/VFH/Zone/Touch/Balls_Touched, 3
/avatar/parameters/OGB/Pen/Knot, 1

```

## Configuration settings

Below I will cover what each of the settings in the file does.

Name - a reference to the name of the avatar pulled from the avatar file. This is simply for reference within the program on the UI.

base_arousal_increase (0.0 - 1.0) - sets the default max that arousal can increase. This value is multiplied by value assigned to each socket.

arousal_decay (0.0 - 1.0) - Amount arousal decreases after a delay

touch_timeout (0 - 999) - Two values referencing seconds. The first value is the timeout before arousal starts to decay, before it reaches 1.0 (default "full hard") if not touched. The second is the timeout before arousal starts to decay after arousal is above 1.0 and any zones are not touched.

split_arousal (true/false) - Enable if you are setting two parameters to increase at separate start values. An example of this is Fara's Penis asset which has Erect and Arousal, which make it hard and come out of the sheath respectively.

split_param_start (0.0 - 2.0) - When the second parameter starts to increase. **Note**: Presently this is a direct correlation from when it starts at a 0 value. if you set it above 1.0, it will presently never reach 100% on the radial value

arousal_parameters (parameter name(s)) - The names of the variables from the list below that will be used when sending the arousal messages (OSC messages to VRChat to change the radial value for your asset)


### Parameters:

The parameters are specific and need to be present in the config file. Each has an associated start value which is when it will trigger.

Each parameter can be assigned to any value on your avatar, however sps, pre, and throb are boolean (on/off) values and erect and aroused are float (radial, 0.0 to 1.0) values. erect and aroused can be used interchangeably if you only have one radial option for whatever asset you are using.

All parameters will be the VRCFury generated name for them, which can be found from the OSCGoesBrr Avatar Debugger while you are logged into VRChat.

When adding the parameter, include the VF###_ before the parameter name in the debugger.


### Plug/Socket Definitions

If using the config tool or letting the main program generate the file, these should be automatically added. This list will not update on existing configurations. If you have added plugs or sockets to your avatar you will either need to manually add them or generate a new config file.

Each plug and socket has a float (0.0 to 1.0) value that is used as a multiplier on the arousal increase value. This allows you to configure how "sensitive" you are from each plug and socket.

Each plug and socket OSC definition should be generated with a relevant type based on what it is from VRCFury. If you want to change these or add them manually the types are as follows:

1 - Plugs/Velocity |
3 - Touch Zones |
6 - Holes/Sockets |
7 - Rings


Once you have configured the file, it attempts to automatically update the parameter names from the OSC file generated by VRChat so you shouldn't need to update the names between avatar updates.
