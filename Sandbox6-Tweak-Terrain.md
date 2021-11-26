[[images/TweakTerrain.png]]
# +Update Editor  
Certain objects in the sandbox have specifically been designed to be edited on the fly. This button takes you to the options to edit the objects. Select the object and click the +Edit Selected button. 
## +Edit Selected  
If an object has aspects that can be edited, they will show up as buttons after you click this button.  
### --object edit--  
List of buttons to edit aspects of the selected object. If there are not edit options for the object, no buttons will show up.  
# Pulse Asteroid  
This button pulses the selected asteroid. This only works for the asteroids in the Icarus region near station Speculator (sectors J4 - L8).  
# Jump Corridor Off 
This button toggles the Jump Corridor function between on and off. The button text shows current state. The jump corridor is set up between the skeleton stations (Icarus, Kentar, Astron, Lafrina, Teresh). All the players dock at one of these stations and then a relay officer requests that they take the jump corridor to one of the other stations. This directs the sandbox to undock the players, move them to the designated sector near the station, despawn the current region and spawn the designated region.  
# +Station Manipulation  
This button brings up various options to change aspects of stations in the sandbox.  
## +Station Operations  
This button lets you select the actions a selected station can or cannot take.  
### +Select Station 
This button only shows up if a station is not already selected.  
### Probes On->Off  
This button toggles between the station having the ability to resupply probes or not.  
### Repair On->Off  
This button toggles between the station having the ability to repair a ship's hull or not.  
### Energy On->Off  
This button toggles between the station having the ability to resupply power to a ship or not.  
### Fix Probes On->Off  
This button toggles between the station having the ability to fix a ship's probe launcher or not.  
### Fix Hack On->Off  
This button toggles between the station having the ability to fix a ship's hacking system or not.  
### Fix Scan On->Off  
This button toggles between the station having the ability to fix a ship's scanners or not.  
### Fix C. Maneuver On->Off  
This button toggles between the station having the ability to fix a ship's combat maneuver system or not.  
### Fix Destruct On->Off  
This button toggles between the station having the ability to fix a ship's self destruct system or not.  
### Fix Slow Tube On->Off  
This button toggles between the station having the ability to fix a slowly loading missile tube or not.
## +Station Defense  
This button brings up options related to configuring and enabling station defenses.  
### +Select Station  
This button only shows up if a station is not already selected.
### +Defense Fleet  
This button brings up options to configure and create a station defensive fleet.  
#### Avg Speed off  
This button toggles between taking the defensive fleet, calculating the average impulse speed, then setting all the ships in the fleet to have the same impulse speed or leaving the impulse speed of the defensive fleet alone. The text of the button shows the current status.  
#### +1 player strength: 19*    
This button lets you set the relative strength of the defensive fleet. The text of the button has the following meaning: "1" = the current ratio of fleet strength to player strength, "19" = the current player strength multiplied by the ratio and the asterisk, if present means that the relative strength calculation has been selected rather than the fixed strength value for the defensive fleet strength.
- 1/4
- 1/2
- 1*
- 2
- 3
- 5
- 8
#### +Set Fixed Strength  
This button lets you select and/or configure the fixed strength of the defensive fleet. If an asterisk is present, that means the fixed strength option has been selected instead of the relative strength option.  
- 250 - 50 = 200  
This button increments the fixed strength value. The text of the button has the following meaning: 250 = the current fixed strength value, "-" = minus, 50 = decrement value, "=" = the new value will be the following number after you click the button and 200 = the new value after clicking the button.  
- 250 + 50 = 300  
This button decrements the fixed strength value. The text of the button has the following meaning: 250 = the current fixed strength value, "+" = plus, 50 = increment value, "=" = the new value will be the following number after you click the button and 300 = the new value after clicking the button.  
#### +Random-U  
This button brings up options to let you configure the composition of the fleet. The first word of the text of the button indicates the selected group type. The letter after the hyphen indicates any restrictions that might be present. Be careful mixing the groups and restrictions. You could end up in an infinite loop if you're not careful.
- +Group Random  
This button selects the category of ship to use to create the fleet.  The last word on the text of the button indicates the current selection.  
  - Random*  
All ships are possibilities.  
  - Fighters  
Select from the fighter class for the fleet.  
  - Chasers  
Select ships with a warp or jump drive.  
  - Frigates  
Select frigate class ships.  
  - Beamers  
Select ships that use beams (no missiles).  
  - Missilers  
Select ships that only shoot missiles (no beams).  
  - Adders  
Select only Adder type ships or ships based on the adder frame.  
  - Non-DB  
Select non-stock Empty Epsilon ships.  
  - Drones  
Select drone class ships only.  
- +Exclude-U  
This button lets you place exclusion filters on your selection. The letter(s) after the hyphen indicate the exclusions in place.  
  - Unusual*  
The letter representation for this exclusion is U.  
The unusual ships are those that probably should not be typical selections when generating a fleet. They include things like command bases, weapon platform variations, specialized freighters and one-off ships designed for specific missions.  
  - Warp  
The letter representation for this exclusion is W.  
This excludes ships with warp drives.  
  - Jump  
The letter representation for this exclusion is J.  
This excludes ships with jump drives.
  - Nuke  
The letter representation for this exclusion is N.  
This excludes ships equipped with nuclear missiles.  
- selectivity:full  
This button cycles through three selectivity states: full, less/heavy and more/light. The selection algorithm picks a ship and compares it with the amount of enemy fleet strength remaining. If the ship selected is higher, pick again until you get something lower than the remaining strength. For fewer but heavier ships the selection pool consists of X heavy ships at heavy end of the possible ships for the fleet strength. The pool size (X) can be modified. For the biased options, there are buttons provided to change the size of the selection pool:  
- Increase Pool: 5  
Use this button to increase the size of the pool by 1. The number on the button represents the size of the selection pool.  
- Decrease Pool: 5  
Use this button to decrease the size of the pool by 1. The number on the button represents the size of the selection pool.  
### +Inner Ring  
This button lets you configure and set the inner ring of defenses. Right now, that's only defense platforms.
#### +Platforms: 3  
This button lets you set the number of defense platforms in a circle around the station.  
- v from 3 to 2  
This button decreases the number. The text of the button has the following meaning: "v" = decrease, 3 is the current value and 2 will be the new value after you click the button.  
- ^ from 3 to 4  
This button increases the number. The text of the button has the following meaning: "^" = increase, 3 is the current value and 4 will be the new value after you click the button.  
#### +Orbit: No  
This button lets you set the orbit parameters of the defense platforms.  
- Orbit > Fast  
Orbit clockwise quickly.  
- Orbit > Normal  
Orbit clockwise.  
- Orbit > Slow  
Orbit clockwise slowly.  
- No*  
Don't orbit.  
- Orbit < Fast  
Orbit counterclockwise quickly.  
- Orbit < Normal  
Orbit counterclockwise.  
- Orbit < Slow  
Orbit counterclockwise slowly.  
#### Spawn Def Platforms  
Once you have configured the defense platforms, click this button to spawn them.  
### +Outer Ring  
This button lets you configure and set the outer ring of defenses for the station.  
#### +Platforms: 3  
This button lets you set the number of defense platforms in the outer ring.  
- v from 3 to 2  
This button decreases the number. The text of the button has the following meaning: "v" = decrease, 3 is the current value and 2 will be the new value after you click the button.  
- ^ from 3 to 4  
This button increases the number. The text of the button has the following meaning: "^" = increase, 3 is the current value and 4 will be the new value after you click the button.  
#### +Mines: No  
These buttons let you set up mines in the outer defense ring. There can be up to nine outer rings of mines broken up into an inline ring of up to three rings in the middle, an inside ring of up to three rings and an outside ring of up to three rings.  
- +Inline: 0  
This button provides the buttons to configure the number of inline rings and the inline ring orbit configuration. The number of gaps in the inline ring corresponds to the number of defense platforms (if present). The number on the button text indicates the current setting. This ring is entitled inline because it is inline with the defense platforms. Should you configure the mines to orbit the station, the defense platforms will orbit with the mines.  
  - ^From 0 to 1  
This button will increase the count of mine rings from zero to one.  
  - +Orbit: No  
This button brings up the orbit configuration choices for the outer inline mine ring. "No" indicates the current setting.  
  - V Gaps from 3 to 2  
The gap configuration buttons only appear if there are zero defense platforms configured for the outer ring. This button decreases the number of gaps in the mine ring.  
  - ^ Gaps from 3 to 4  
The gap configuration buttons only appear if there are zero defense platforms configured for the outer ring. This button increases the number of gaps in the mine ring.  
- +Inside: 0  
This button reveals the buttons to configure the outer inside mine ring. Zero to three rings are possible. 0 at the end of the button text indicates the current configuration. 
  - ^ From 0 to 1  
This button increases the number of outer inside mine rings.  
  - +Orbit: No  
This button brings up the orbit configuration choices for the outer inside mine ring. "No" indicates the current setting.  
  - V Gaps from 3 to 2  
This button decreases the number of gaps in the mine ring. There are no defense platforms for this ring.  
  - ^ Gaps from 3 to 4  
This button increases the number of gaps in the mine ring. There are no defense platforms for this ring.  
- +Outside: 0  
This button reveals the buttons to configure the outer outside mine ring. Zero to three rings are possible. 0 at the end of the button text indicates the current configuration. 
  - ^ From 0 to 1  
This button increases the number of outer outside mine rings.  
  - +Orbit: No  
This button brings up the orbit configuration choices for the outer outside mine ring. "No" indicates the current setting.  
  - V Gaps from 3 to 2  
This button decreases the number of gaps in the mine ring. There are no defense platforms for this ring.  
  - ^ Gaps from 3 to 4  
This button increases the number of gaps in the mine ring. There are no defense platforms for this ring.  
#### +DP Orbit: No  
This button brings up the orbit configuration choices for the outer ring defense platforms. "No" in the button text indicates the current setting.
#### Spawn outer defense  
Once you have completed the defense configuration, click this button to spawn the outer defenses. I suggest you experiment with these settings to get what you want before trying these during a gaming session. No "undo" facility has been developed for this aspect of the sandbox.  
### Autorotate No  
This button toggles the station's auto-rotate function. Auto-rotate is useless for small and medium bases. For large and huge bases, it makes it more challenging for attackers to destroy the base because the presented shield facing changes as the base rotates.
## +Station Report  
This button brings up a list of buttons for the stations in the region.
### List of buttons: one for each station in the region.  
Each button reports the station's characteristics when clicked. Characteristics include:  
Sector name, Station call sign, station type, station faction, friendliness rating;  
Whether or not it it does the following: share energy, repair hull, restock scan probes;  
Whether or not it fixes the following: probe launch, hacking, scanners, combat maneuver, self destruct, slowed tube load;  
For each missile type, availability, type of availability and reputation cost, cost multipliers and max refill for friends and neutrals;  
Available services and their costs, which may include zero or more of the following: shield overcharge, reinforcements, supply drop, sensor boost (including range), fast probes (type, cost, quantity, speed), remote warp jammer (type, cost, quantity, speed, jam range);  
Idle defense fleet information (number and type);
Goods (sell list: type, cost, quantity; trade list; buy list: type, price)
## +Station Goods  
This button lets you configure what goods are available at the selected station. Note: the prices are set at random. Future planned enhancement to allow the price to be configured.
### +Sell Components  
This opens up the list of components so you can add or delete a component to the list of what a station has available to sell to the player.  
- List of buttons: one or two (add or del) for each component good.  
### +Sell Minerals  
This opens up the list of minerals so you can add or delete a mineral to the list of what a station has available to sell to the player.  
- List of buttons: one or two (add or del) for each mineral good.  
### +Buy Components  
This button lets you add a component to the list the station will buy. Buyers are fairly rare in the current universe.  
- List of buttons: one for each component good (Add or Del)  
### +Buy Minerals  
This button lets you add a mineral to the list the station will buy. Buyers are fairly rare in the current universe.  
- List of buttons: one for each mineral good (Add or Del)
### +Trade Goods  
This lets you identify what the station will trade for one of the goods in its sell list.
- food Add (or Del)
- medicine Add (or Del)
- luxury Add (or Del)
## +Station Probes  
This button opens up the specialized probes configuration for the station.
### +Faster Probes  
These probes are purchased in kits, The player can attach these to normal probes. Each type goes faster then normal probes.
- Mark 3:0 (current) Add  
The 0 in the text indicates the current amount available. There is either an add or a del button. Stations only off one kind at a time, so adding a different type removes the other types.  
- Screamer:0 (current) Add
- Gogo:0 (current) Add
### +Warp Jammer Probes
      - Snag:0 (current) Add
      - Mire:0 (current) Add
      - Swamp:0 (current) Add
### +Sensor Boost Probes
      - Spectacle:0 (current) Add
      - Binoc:0 (current) Add
      - Scope:0 (current) Add
# +Minefield
  - +Shape: Arc
    - Arc*
    - Line
    - Circle
    - Cubic interpolation
  - +Width: 1
    - Width 1*
    - Width 2
    - Width 3
  - +Radius: 8 (only appears if circle is the shape)
    - Radius 8 -> 7
    - Radius 8 -> 9
  - Center Point (appears for shape Arc)
  - Start Point (appears for shape Line)
  - Center of Circle (appears for shape Circle)
  - add point (appears for shape Cubic)
  - finalize (appears for shape Cubic)
  - cancel (appears for shape Cubic)
- +Move Selected (only appears if object selected)
  - >Click Move Pos<
- +Probes
  - Stop
  - Resume
  - Divert
  - Create
  - Accelerate
  - Decelerate
- +Commerce
  - Skeletal Off
  - List of buttons: one for each spawned region. Toggles commerce for the region