# Configure your Instance Profile

***

### Contents: 
- [[Preparing to Edit|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#preparing-to-edit]]                                      
- [[Naming your Server|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#naming-your-server]]
- [[Game Mode|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#game-mode]]
- [[Inventory Size Multiplier|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#inventory-size-multiplier]]
- [[Assembler Speed/Efficiency Multiplier|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#assembler-speedefficiency-multiplier]]
- [[Refinery Speed Multiplier|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#refinery-speed-multiplier]]
- [[Online Mode|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#online-mode]]
- [[Max Floating Objects|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#max-floating-objects]]
- [[Environment Hostility|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#environment-hostility]]
- [[Auto Healing|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#auto-healing]]
- [[Enable Copy Paste|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#enable-copy-paste]]
- [[Auto Save|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#auto-save]]
- [[Weapons Enabled|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#weapons-enabled]]
- [[Show Player Names on Hud|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#show-player-names-on-hud]]
- [[Thruster Damage|https://github.com/Dynamictivity/hecpanel/wiki/Instance-Profiles#thruster-damage]]
- [[Cargo Ships Enabled|]]
- [[Enable Spectator|]]    
- [[Remove Trash|]]
- [[World Size Km|]]
- [[Respawn Ship Delete|]]
- [[Reset Ownership|]]
- [[Welder/Grinder Speed Multipliers|]]
- [[Realistic Sound|]]
- [[Client Can Save|]]
- [[Hack Speed Multiplier|]]
- [[Permanent Death|]]
- [[Spawn Ship Time Multiplier|]]
- [[Procedural Density/Seed|]]
- [[Destructible Blocks|]]
- [[Enable Ingame Scripts|]]
- [[Enable Oxygen|]]
- [[View Distance|]]
- [[Scenario Subtype|]]
- [[Asteroid Amount|]]

---
#### Preparing to Edit

Login into the [Control Panel](http://panel.hostedspaceengineers.com/) with your Hosted Engineers credentials. Click Instance Profiles.

![](https://lh3.googleusercontent.com/bMcWL6pZJ1p6x2PXK5C71Gi8ESQVYiReoAuT0a7YTg=w946-h89-no)
To create a new Instance Profile, click Add New. 

![](https://lh3.googleusercontent.com/aos-nejv5xPHoxafrQTQDBP4MrUvXAc6HSJizkL7Qg=w87-h37-no)

Or to configure a pre-existing Instance Profile, click the gear symbol under the Actions heading of your desired profile.

![](https://lh3.googleusercontent.com/K1cdPkQKCP2in6S6oTNk2YvWXH5uFriYgl34rTeMHg=w87-h68-no)

#### Naming your Server

It is recommended that you give your Instance Profile a unique name to indicate its purpose. This is so it can be <i>easily</i> used as a reference. 

****i.e****

![](https://lh3.googleusercontent.com/WLfFvMLlzR98v41jiAR-hYWUsJqp9wTB1Wztf8IVVA=w359-h60-no)

The image above can be used for your Creative profile configuration, while the image below can be used for your Survival profile configuration.

![](https://lh3.googleusercontent.com/fVtVXzQ9JPyGpjGImRLsWZaPRM1h61qrlnO0yVU1mQ=w359-h60-no)

#### Game Mode

There are two Game Modes in Space Engineers, Survival Mode and Creative Mode.

<b>Survival Mode:</b>

Players need to harvest ore, use the refinery to refine ore to ingots, produce construction components in the assembler and then manually build blocks on site using a welder tool. The management of resources aims for realism (inventory capacity, processing speeds). Players need to watch uranium in reactors and energy in their space suit. If the player dies, he is respawned in his medical room. If he does not have a medical room, then he is respawned in a rescue ship at a distant location in the sector.

<b>Creative Mode:</b>

Players have the ability to spawn an infinite number of blocks, unlike Survival Mode where blocks must be welded and built in a time-consuming fashion. In this mode, players are immune to damage and status effects.

####Inventory Size Multiplier 

The default Inventory Size is set to 400 Liters. To calculate how large your Inventory Size will be based off your number selection, multiply your chosen number by 400. 

****ie****

|  x1  | x2  | x3 | x4 | x5 |
|----|----|----|----|----|
|  400L | 800L | 1200L | 1600L | 2000L |

Your <b>volume</b> indicates your Inventory Size.

![](https://lh3.googleusercontent.com/h7Zhq5ajfa8lQkOaICe5bsbh69B4HNfZkxW6PGz8Hw=w204-h300-no)

####Assembler Speed/Efficiency Multiplier

***__Assembler Speed:__***

Increasing this number above 1 will multiply the default speed of all Assemblers by your chosen number.

****i.e****

x2 = Double the speed

x3 = Triple the speed

Beware: The higher you increase this number, the higher productivity that will occur on your server over a given time. This will result in a faster increase of your world map size.

***__Assembler Efficiency:__***

Increasing this number above 1 will multiply the default efficiency of all Assemblers by your chosen number. Efficiency is defined by the number of ingots used o

****i.e****

x2 = Double the efficiency

x3 = Triple the efficiency


Beware: The higher you increase this number, the higher productivity that will occur on your server over a given time. This will result in a faster increase of your world map size.

__Note:__

It is recommended that you set both the speed and efficiency to the same value. 

####Refinery Speed Multiplier

Increasing this number above 1 will multiply the default speed of all refineries by your chosen number.

****i.e****

x2 = Double the speed

x3 = Triple the speed

Beware: The higher you increase this number, the higher productivity that will occur on your server over a given time. This will result in a faster increase of your world map size.

####Online Mode

There are two types of Online modes that you can choose from. The first option is PUBLIC and everyone has the ability to join your server. The second option is PRIVATE and only members in your steam group can join if they have the IP address. 

For a Tutorial on how restrict your server to your steam group, click here. (Not currently available)

####Max Floating Objects

Maximum number of small objects floating in space. [ore, ingots, and components]
WARNING - Values higher than 64 can significantly affect performance!
For large servers with significant traffic, it is recommended you configure this setting below 20 or set to 0. Configuring this to 0 will force all mining to solely be done with a drill ship. 

####Environment Hostility

There are 4 levels of Environment Hostility. Each level represents the frequency of meteor showers.

- SAFE --> No Meteor Showers
- NORMAL --> Occasional Meteor Showers 
- CATACLYSM --> Frequent Meteor Showers
- CATACLYSM_UNREAL --> Constant Meteor Showers


####Auto Healing

Auto-healing heals players during periods where they are not receiving injuries. For more realistic game play, it is recommended you turn this off. 

####Enable Copy Paste

Copy/Paste allows you to create a new ship or station directly from your clipboard. This option will only work in Creative Mode.

####Auto Save

Toggle on/off the option for your server to automatically save. 

####Weapons Enabled

Enable/Disable all weapons and explosives. 

####Show Player Names on Hud

When set to "True," each player can see names of other players above their characters. You can toggle your personal broadcasting off/on by pressing the letter, "o" on your keyboard.

####Thruster Damage

Thruster flame deals damage to blocks, players and small objects.

Thruster Damage On --------------------------- Thruster Damage off

![](https://lh3.googleusercontent.com/QhItOQgsSPDeB1tmAwXePCHqc_k02c1bwUm5SaiOhgE=w300-h168-no)   ![](https://lh3.googleusercontent.com/l2FDQDepiiZ_GiDvlfqrl4Zu4zJhPwJ6lt6ktorZaeI=w300-h168-no)