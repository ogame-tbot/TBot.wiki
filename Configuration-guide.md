# TBot
## General help for the bot instance_settings.json file.

This is a general guide to setting up TBot. If you need specific help, please write us a message on the Discord server:

[![Stories in Ready](https://discordapp.com/api/guilds/801453618770214923/widget.png?style=banner2)](https://discord.gg/NZSaY4aQ7J)

### Log in

```
  "Credentials": {
    "Universe": "",
    "Email": "",
    "Password": "",
    "Language": "",
    "LobbyPioneers": false,
    "BasicAuth": {
      "Username": "",
      "Password": ""
    },
```    

In the "Credentials" section, enter the information as follows.

"Universe": "",			is the name of your universe with a capital initial letter

"Email": "",			is the address you use to log in to Ogame

"Password": "",			is the password you use to log in to Ogame

"Language": "",			is the language setting of your universe, in non-capital letters	

"LobbyPioneers": false,		is only for the Pioneers Lobby, if you are not sure, leave it out, otherwise set it to true

"Universe" is the name of your universe with a capital initial letter (e.g. ___Myuniverse___ ). "Email" is the address you use to log in to Ogame and the "Password". The "Language" setting consists of the two letters that represent the language setting of your universe, in non-capital letters(e.g. **en, es, it, fr, ar** etc.), which is also the country of the server. `LobbyPioneers` is only for the Pioneers Lobby, set it to **true** and use your credentials in the `username` and `password` fields.


### Connection
```
  "General":
    "Host": "localhost",
    "Port": "8080",

```
In this section, the `Host` setting is used so you can access the game in the browser and play. For example, if you leave localhost, you'll access the game in the address ***http://localhost:8080/game/index.php*** , but it'll only be accessible from your computer. If you set it to your computer's local network IP address, (ex. 192.168.1.10), you can access it at  ***http://192.168.1.10:8080/game/index.php*** and so on. As for the `Port`, you can use any port you want, just try not to set it to anything another program is using.

This is not the bot's WebUI, the port for the WebUI is defined in the setting.json file and is **http://localhost:9090** by default.
From the WebUI you can access and edit the instance_setting.json file, access the log with sorting functions, and access the game.

#### Proxy Settings and else for connection:

    "Proxy": {
    "Enabled": false,
    "Address": "",
    "Type": "socks5",
    "Username": "",
    "Password": "",
    "LoginOnly": true
    },
    "CaptchaAPIKey": "",
    "CustomTitle": "",
    "SlotsToLeaveFree": 1

`Enabled` refers to as where you want to use a proxy or not. If you want it set to ***true***. `Address` is the Proxy's IP address, and type can be for example ***socks4, socks5***, etc, depending on your proxy. Also, you can write here the `Username` and `Password` to login to your proxy service. If `LoginOnly` is set to true, TBot only uses it to login to the game.

`CustomTitle` will modify the titlebar of the command prompt or shell window where TBot is running, which helps ID the account it is working on.
`SlotsToLeaveFree` refers to how many slots will missions sent by TBot leave free for playing or contingency, so as to not take all spaces up. This setting is overridden when being attacked, so be careful to procure many free slots in the game via the Store or increasing computing research.

## SleepMode
```
	"SleepMode": {
		"Active": false,
		"GoToSleep": "23:15",
		"WakeUp": "07:05",
		"PreventIfThereAreFleets": true,
		"TelegramMessenger": {
			"Active": false
		},
```
Sleep Mode settings go as follows:
`Active` must be set to true or false. If true, TBot will turn itself off completely at the `GoToSleep`set time, and it takes into account SERVER TIME (your computer or server), TBot will then wake up at the time set in the `WakeUp` line (notice 24 hr format). If `PreventIfThereAreFleets` is set to true, TBot will wait for fleets to return before going into sleep mode, else it will not wait. The `TelegramMessenger` setting here lets you know via message that TBot is about to go to sleep. Sleep mode means the program does not interact with Ogame servers, so take into account that all other missions and even the defender setting will be overlooked during sleep.

### AutoFleetSave 
```
		"AutoFleetSave": {
			"Active": true,
			"OnlyMoons": true,
			"DeutToLeave": 200000,
			"Recall": true,
			"DefaultMission": "Deploy"
		}
```
can be enabled to make your fleet fly before entering SleepMode. If `OnlyMoons` is set to true, it will only make fleets on moons fly. `DeutToLeave` is set for all fleet takeoff locations. If `Recall` is enabled, TBot will recall the fleet in time for it to return home by the `WakeUp` time. `DefaultMission` can be set to 'Deploy', 'Colonize', 'Harvest', or 'Spy' to define the mission used to send the fleet.

## Defender
```
	"Defender": {
		"Active": true,
		"CheckIntervalMin": 1,
		"CheckIntervalMax": 22,
		"IgnoreProbes": true,
		"DefendFromMissiles": true,
		"IgnoreWeakAttack": false,
		"WeakAttackRatio": 3,
		"RandomActivity": true,
		"Home": {
			"Galaxy": 1,
			"System": 1,
			"Position": 1,
			"Type": "Planet"
		},
```

The Defender Settings begin with the `Active` setting, which is set to true or false. If it is set to true, TBot will check for attacks at a random time set between the following options `CheckIntervalMin` and `CheckIntervalMax`, which are set in minutes. If `IgnoreProbes` is set to true, TBot will do nothing if attacked by probes (not spying missions, just probes in the attacking fleet). ___Defender will also ignore `WeakAttacks`, when the next setting is set to true, and the `WeakAttackRatio` setting works as follows: if it is set to for example 2, it will **NOT** ignore if attacking fleet is over 1/2 of your fleet, or if set to 3, it will **NOT** ignore if attacking fleet is over 1/3 of your fleet. If say you want it to ignore everything except a fleet as big as yours, you can set it to 1 or if you want it to ignore fleets less than double the size of your fleet, you can set it to  0.5.___
The actions TBot does once an attack is being received and is **not** ignored begins with the `Autofleet` setting, which when set to true will send you a message if specified to do so in the `TelegramMessenger` and it will let you know the player attacking, where the attack is being sent to, and if your espionage tech is high enough, the composition of the attacking fleet. This setting can be set to true or false. Also, TBot will then schedule and send your fleet to another place in order to save it from the attack. 
Other actions by the Defender settings are `SpyAttacker`, `MessageAttacker` and `TelegramMessenger`  which are self explanatory,  and `Alarm`, which if set to true, will play a loud sound in your computer (useless if TBot is in a remote server) .

###Autofleet
###WhiteList
The `WhiteList` setting, tells TBot which players (by their Ogame ID) are allowed to attack your account even when Defender is active.
###SpyAttacker
###MessageAttacker
###TelegramMessenger
###Alarm
## Brain
This section controls most of the actions in TBot, specially when it comes to building things and researching.

      "Brain": {
        "Active": true,

The above setting turn all of the Brain functions on or off.
### Transports
The Transports section sets a kind of ship and a planet of origin from which resources will be sent to other planets. The `DeutToLeave` setting is the ammount of Deuterium to be left in the origin coordinates. If you set the `"Exclude":` to some coordinates, it will not ship resources or build things in those coordinates.
### AutoMine
"AutoMine": {
			"Active": true,
This section turn on or off the AutoMine actions, which include settings for the maximum levels for all the buildings you want on your planets/ moons. For example, the line:

      "MaxMetalMine": 40,
      "MaxCrystalMine": 35,
means the max metal mine to be built by the brain is a level 40 mine, etceteras.
The following lines:

      "OptimizeForStart": true,
      "PrioritizeRobotsAndNanites": false,
      "BuildDepositIfFull": false,
      "DepositHours": 6,
      "MaxDaysOfInvestmentReturn": 365,
      "DeutToLeaveOnMoons": 1000000,
      "CheckIntervalMin": 10,
      "CheckIntervalMax": 20
are especially useful in the beginning, when your priorities in terms of buildings have to do with getting Nanites built and your deposits with some space. Also in the initial part of the game, it is important for the Brain to check often what needs to be built.
### LifeformAutoMine
### LifeformAutoResearch
### AutoResearch
When this setting is set to true, TBot will do the research in the planet set, much like the brain builds things. So you set the levels of technologies you want, a Target planet to do the research, an origin and type of ship to sent the resources to complete the research. It can be the same or a different planet from the `AutoMine` settings.

In the early game, the settings:

      "OptimizeForStart": true,
      "EnsureExpoSlots": true,
      "PrioritizeAstrophysics": true,
      "PrioritizePlasmaTechnology": true,
      "PrioritizeEnergyTechnology": true,
      "PrioritizeIntergalacticResearchNetwork": true,
      "CheckIntervalMin": 10,
      "CheckIntervalMax": 20

  will help you get the Astrophysics going, and in the late game, you can set it to research the only profitable techs, Plasma, Energy ,Intergalactic Research Network, and Astrophysics.
### AutoCargo
### AutoRepatriate
### BuyOfferOfTheDay
## Expeditions
## AutoFarm
## AutoHarvest
## AutoColonize
## AutoDiscovery
## list ship 
* SmallCargo
* LargeCargo
* LightFighter
* HeavyFighter
* Cruiser
* Battleship
* ColonyShip
* Recycler
* EspionageProbe
* Bomber
* SolarSatellite
* Destroyer
* Deathstar
* Battlecruiser
* Crawler
* Reaper
* Pathfinder