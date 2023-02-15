 [Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)

# 1 - General
Todo...

# 2 - Settings
Todo...

# 3 - List of events
## Events

#### Chat Bits
When someone spends bits on your channel

#### Chat commands
Allow you to create chat commands and execute actions with them

#### Chat Follows
When someone follows your channel

#### Channel points
Allows you to create channel points rewards and fully configure them and bind some actions to them

NOTE : This event adds a Channel point redeem into your Twitch channel. All settings must be set in the game. If the channel points are disabled, it will be hidden in your Twitch channel too. But if you delete this event from your game, it will delete them from your twitch channel also.

#### Chat Raids
When someone raids your channel

#### Chat Subscriptions
When someone subscribe or subgifts

#### Dummy
Is like a function. Dummy event that can get triggered by other events

#### Level ended
When you exit a map

#### Level paused
When you pause a map

#### Level resumed
When you resume a map

#### Level started
When you enter a map

#### Voice Attack Command
Bing Voice Attack commands in BS+

## Conditions
#### Chat Request
 - Queue Duration
 - Queue Size
 - Queue Status
#### Event
 - Always Fail
 - Disabled
 - Enabled
#### GamePlay
 - In Menu
 - Playing Map
#### Misc
 - Cooldown
#### OBS
IMPORTANT : Require OBS websocket and mod setup
 - Is connected
 - Is in scene
 - Is in studio mode
 - Is not connected
 - Is not in scene
 - Is not in studio mode
 - Is not recording
 - Is not streaming
 - Is recording
 - Is streaming
## Actions
#### Camera2
 - Switch to default scene
 - Switch to scene
 - Toogle Camera
#### Chat
 - Send message
 - Toogle Emote Only
 - Toogle visibility
#### Emote Rain
 - Custom Rain
 - Emote Bomb Rain
 - SubRain
#### Event
 - Execute dummy
 - Toogle
#### GamePlay
IMPORTANT : Require NoteTweaker
 - Change Bomb Color
 - Change Bomb Scale
 - Change Debris
 - Change Light Intensiity
 - Change Music Volume
 - Change Note Color
 - Change Note Scale
 - Pause
 - Quit
 - Restart
 - Resume
 - Spawn Bomb Pattern
 - Spawn Squat Walls
 - Toogle Hud
#### Misc
 - Delay
 - Play Sound
 - Wait Menu Scene
 - Wait Playing Scene
#### Note Tweaker
 - Switch Profile
#### OBS
IMPORTANT : Require OBS websocket and mod setup
 - Rename Last Record
 - Set Record Filename Format
 - Start Recording
 - Start Streaming
 - Stop Recording
 - Stop Streaming
 - Switch Preview To Scene
 - Switch To Scene
 - Toogle Source
 - Toogle Source Audio
 - Toogle Studio Mode
 - Transition
#### Song Chart Visualizer
 - Toogle Visibility
#### Twitch
 - Add Marler
 - Create Clip



# 4 - Configuring VoiceAttack

## Install & Configure VoiceAttack

To begin, install VoiceAttack from Steam or by downloading the installer at [https://voiceattack.com/](https://voiceattack.com/).

Once installed, it's recommended to follow the instructions/tutorial for the best experience. Additional information can be found in their documentation at [https://voiceattack.com/VoiceAttackHelp.pdf](https://voiceattack.com/VoiceAttackHelp.pdf).

## Plugin Installation

First, close VoiceAttack. Next, download the latest version of the plugin **[BeatSaberPlus_VoiceAttackM.dll](https://plugin.beatsaberplus.com/BeatSaberPlus_VoiceAttackM.dll)**. Then, navigate to the VoiceAttack installation folder, and look for the "**App**" folder. Create a new folder inside the "**App**" folder called "**BeatSaberPlus**", then move the downloaded **DLL** file into this new folder.

The folder structure should now look like this:
![](Pictures/ChatIntegrations/va_plugin_folder.png)

## Enabling Plugins in VoiceAttack

Open VoiceAttack and click the wrench icon located at the bottom right corner of the main window to access the settings. Check to ensure that the **Enable Plugin Support** box is selected. Save the settings and restart VoiceAttack as prompted.

![](Pictures/ChatIntegrations/va_plugin_enabling.png)

If everything was done correctly, BeatSaberPlus messages should appear in the log.

![](Pictures/ChatIntegrations/va_plugin_log.png)

## Creating you first voice command

To manage and create commands on the main window of VoiceAttack, locate the big square icon with a pen next to the profile name and click on it. This will open a new window that allows you to manage and create commands.

Click on the "New Command" button and a new window will appear. Enter "My first command" in the "When I say" input at the top, then press OK and Done on the previous window.

To test the command, say "My first command" on your mic. If it worked, you should see it appear in the main window with a green square.

![Command Creation](Pictures/ChatIntegrations/va_command_creation.png)

## Binding to BeatSaberPlus

After creating the command, go to BeatSaberPlus, ChatIntegration and click on the "New" button on the right panel. Create a "VoiceAttackCommand".

In the middle of the screen, you will see the details about the event you just created and a "Rebind" button. Click on it and say "My first command" to your mic. If everything worked, BS+ should catch it and show that it's bound to the event. You can now configure your event and add conditions and actions.

![OBS Integration A](Pictures/ChatIntegrations/va_bs_a.png)
![OBS Integration B](Pictures/ChatIntegrations/va_bs_b.png)

# Configuring OBS Integration

The OBS features are fully integrated into the ChatIntegration module. You don't need to install any other modules or mods but you do need to configure it if you are on a different port or have entered a password into your Websocket server.

Different features are listed at the top and you can perform some actions within OBS Studio.

### **How to install OBS Websocket**
Not available with StreamlabsOBS
1. Download the latest version of the Websocket on Github [here](https://github.com/obsproject/obs-websocket/releases). Version 5 is incompatible with BS+. Please download version 4.  
Select your file correspond of your computer os. For Windows, you can use **...Windows-installer.exe** to install the plugin automatically. You can also download the zip file if you want do it manually
2. Execute this file to bring up the installation window.  <picture style="display:flex;">
  <img alt="BeatSaberPlus_Accessing_MultiplayerPlus_mod_panel" src="Pictures/ChatIntegrations/BSPlus_ChatIntegrations_OBS_WS_Install.png"  width="400px">
</picture>  Install it and when its done, you can close it 

3. Open OBS Studio. In your first run of OBS with the Websocket, it's automatically setup. To see the Websocket settings, go to **Tools -> Websockets Server Settings (4.x Compat)**

### **How to setup OBS Websocket**
to do...

<!-- description - dependences - install - config - notes -->

 [Return to the Wiki home](https://github.com/hardcpp/BeatSaberPlus/wiki)