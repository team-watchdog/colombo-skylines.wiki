This is the official guide on how to port Colombo Skylines to your PC. Make sure you go through the guide step by step so you don’t miss any important steps.

# 1. Installation
First you have to install city skylines using [Steam: Cities Skylines](https://store.steampowered.com/app/255710/Cities_Skylines/). Cities skylines is available for windows and mac but some mods we have used might not be compatible with mac so we recommend using a windows pc with decent RAM and CPU capabilities.

## 1.1 System Requirements
We recommend using a high powered windows PC to run the Colombo Skylines save file as it is quite heavy on the computer, with a lot of details that are pushing the game engine to its limit. The underlying limits are mentioned below.

- **_Requires a 64-bit processor and operating system_**
- **OS**: Windows® 10 Home 64 bit
- **Memory**: 32 GB RAM
- **Processor**: Intel® Core™ I7 2700K | AMD® Ryzen 7 2700X
- **Graphics**: Nvidia® GeForce™ GTX 580 (1.5 GB) | AMD® Radeon™ RX 560 (4 GB)
- **DirectX**: Version 11
- **Network**: Broadband Internet connection
- **Storage**: 12 GB available space

# 2. Mods & Assets
After the installation is complete, you have to download certain Mods that made the simulation of Colombo possible and some assets that gave the look and feel of Colombo city to the game. To make the process easier we have made workshop collections to easily add the relevant mods and assets. They are categorized according to the type of Assets or Mods that are inside each collection and by subscribing to them you can get the intended mods & assets (_Make sure you add only, don't override existing assets and mods_).

## 2.1 Functionality Mods (_Required_)
[Colombo Skylines: Functionality Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=3300239313)\
This collection of mods help change the functionality of the vanilla game and allow more control over certain functionalities of cities skylines and also allow overriding cities limits. Adding this collection is very much necessary to run the save file without crashing.

## 2.2 Visual Mods (_Optional_)
[Colombo Skylines: Visual Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=3300816822)\
This collection consists of all the mods that make cities' skylines more realistic and beautiful. These mods include shaders, theme editors, etc.

## 2.3 Assets (_Required_)
[Colombo Skylines: Assets](https://steamcommunity.com/sharedfiles/filedetails/?id=3300822019)\
This collection contains all the assets that were used in this save file and the game will crash if these assets are not loaded when the save file is launched.

# 3. Mod & Game Configuration
To have the same functionality we intended when designing the city you need to configure your mods accordingly. 

**IMPORTANT: Make sure you have backups of the save files of cities you have currently active on cities skylines and also the mod configurations for each of the mods you have used.**

## 3.1 Save Files and Config Files

First, download the .crp file here: https://github.com/team-watchdog/colombo-skylines/releases/download/v1.0.0/Colombo.crp

This is the save file that contains our city of Colombo. Next, you must place this into the save file location of your copy of Cities Skylines.

To download other configuration and overlay files you may have to download all the files in the Github repository by going to;
homepage of the colombo-skylines repository -> Code -> Download Zip
![image](https://github.com/user-attachments/assets/9a40ee3e-99fb-4bdd-8e06-90d09bdddbdc)

### 3.1.1 Save File Location
To find the save file Location in your PC, first run the command **_windows + R_**. This will prompt you a window that looks like this,\
![image](https://github.com/user-attachments/assets/fdfea357-7fe2-403d-9665-c2ef1f252485)

In the text field type %localappdata% and enter, this will open up a file directory which shows your local app data. From that folder navigate to;\
**Colossal Order > Cities_Skylines > Saves**


### 3.1.2 Mod Config Files
Mod config files are a bit of a different story as they are not as straightforward as the save file to locate. Some mod files are located in;\
**%localappdata > Colossal Order > Cities_Skylines**

To make the porting easier we made a folder that consists of all the mod config files, save files and all you have to do is navigate to **Colossal Order** File and paste the Cities_Skylines File into that. This will replace the mod config files and change it to the targeted configurations.\
[Local App Data](https://github.com/team-watchdog/colombo-skylines/tree/4961fb466910de8b1e3ea4407b3601238bdbc35a/localappdata)

_Some mods have there config files in the steam app data and to replace these we have to navigate as such;_

Go to steam and go to the city skylines launch page. From there go to;\
_**⚙️ > Manage > Browse Local Files**_

![image](https://github.com/user-attachments/assets/b846d917-5d28-43af-95c5-a316bb7079be)

After you’ve located cities skylines file paste the files provided below to replace the necessary config files to run the game as intended. (This is also where the overlay images are situated if you require those files).\
[Steam App Data](https://github.com/team-watchdog/colombo-skylines/tree/4961fb466910de8b1e3ea4407b3601238bdbc35a/steamappdata)

_**You can pick and choose the necessary config files, but this won’t guarantee you having the same functionality as we intended.**_

## 3.2 Launching the Game
### 3.2.1 Activating the Mods
After all the config files have been copied accordingly you can launch the game from steam. Here you will find there’s a menu item called Content Manager. Go to;\
_**Content Manager > Mods**_\
![image](https://github.com/user-attachments/assets/613fac69-df3c-4cc3-9a2c-8bb7ffda6616)

here you will find the mods you have added to the game. Make sure you tick all the mods to activate them in the game. 

### 3.2.2 Changing Graphics Settings
Before running the game we recommend you adjust the graphic settings according to the capabilities of your PC. Even if you have a high-spec gaming PC, it’s recommended that you keep the Shadows Quality, Textures and Level of Details to medium and increase these values if the PC was able to handle the load.
### 3.2.3 Loading Screen Mod
The Loading Screen mod is very helpful to increase loading speed and negate any errors while loading. It’s good to change some settings in the Loading Screen mod to stop the game from having crashes on the first load.

From the Game Menu go to;\
_**Options > Loading Screen Revisited**_
Here change the settings according to the screenshot provided below.
![image](https://github.com/user-attachments/assets/4a97b5c3-df61-4961-8745-2812e0faed12)

_**Don't Change the prefab skip file location**_

### 3.2.4 Loading the Game 
Finally after all the configurations you can load the game. Navigate to the game menu;\
_**Load Game > Colombo.crp**_\
This will take some time to load and you can see the assets loading. Don't worry about the missing assets that are marked in orange; they are small assets that doesn't change the behavior of the game that much.

## 3.3 After Launch
After launching the game to double check if the configurations are in place you can manually go to each game mod and check if they are set to the intended ways.
[Mod Configurations](https://github.com/team-watchdog/colombo-skylines/wiki/Mod-Configurations)


