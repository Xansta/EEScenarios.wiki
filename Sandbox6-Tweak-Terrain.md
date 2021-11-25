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
This button toggles the Jump Corridor function between toggles between on and off. The button text shows current state. The jump corridor is set up between the skeleton stations (Icarus, Kentar, Astron, Lafrina, Teresh). All the players dock at one of these stations and then a relay officer requests that they take the jump corridor to one of the other stations. This directs the sandbox to undock the players, move them to the designated sector near the station, despawn the current region and spawn the designated region.  
# +Station Manipulation  
This button brings up various options to change aspects on stations in the sandbox.  
## +Station Operations  
This button lets you select the actions a given can or cannot take.
    - +Select Station (only shows up if station not already selected)
    - Probes On->Off
    - Repair On->Off
    - Energy On->Off
    - Fix Probes On->Off
    - Fix Hack On->Off
    - Fix Scan On->Off
    - Fix C. Maneuver On->Off
    - Fix Destruct On->Off
    - Fix Slow Tube On->Off
## +Station Defense
    - +Select Station (only shows up if station not already selected)
    - +Defense Fleet
      - Avg Speed off
      - +1 (current ratio) player strength: 19* (calculated fleet strength: ratio times player strength)
        - 1/4
        - 1/2
        - 1*
        - 2
        - 3
        - 5
        - 8
      - +Set Fixed Strength (asterisk between this and the button above indicates choice between relative and fixed fleet strength)
        - 250 (current) - 50 (decrement) = 200 (result after click)
        - 250 (current) + 50 (increment) = 300 (result after click)
      - +Random-U
        - +Group Random
          - Random*
          - Fighters
          - Chasers
          - Frigates
          - Beamers
          - Missilers
          - Adders
          - Non-DB
          - Drones
        - +Exclude-U
          - Unusual*
          - Warp
          - Jump
          - Nuke
        - selectivity:full
    - +Inner Ring
      - +Platforms: 3
        - v from 3 to 2
        - ^ from 3 to 4
      - +Orbit: No
        - Orbit > Fast
        - Orbit > Normal
        - Orbit > Slow
        - No*
        - Orbit < Fast
        - Orbit < Normal
        - Orbit < Slow
      - Spawn Def Platforms
    - +Outer Ring
      - +Platforms: 3
        - v from 3 to 2
        - ^ from 3 to 4
      - +Mines: No
        - +Inline: 0
        - +Inside: 0
        - +Outside: 0
      - +DP Orbit: No
      - Spawn outer defense
    - Autorotate No
  - +Station Report
    - List of buttons: one for each station in the region. Each button reports the station's characteristics when clicked.
  - +Station Goods
    - +Sell Components
      - List of buttons: one or two (add or del) for each component good
    - +Sell Minerals
      - List of buttons: one or two (add or del) for each mineral good
    - +Buy Components
      - List of buttons: one for each component good (Add or Del)
    - +Buy Minerals
      - List of buttons: one for each mineral good (Add or Del)
    - +Trade Goods
      - food Add (or Del)
      - medicine Add (or Del)
      - luxury Add (or Del)
  - +Station Probes
    - +Faster Probes
      - Mark 3:0 (current) Add
      - Screamer:0 (current) Add
      - Gogo:0 (current) Add
    - +Warp Jammer Probes
      - Snag:0 (current) Add
      - Mire:0 (current) Add
      - Swamp:0 (current) Add
    - +Sensor Boost Probes
      - Spectacle:0 (current) Add
      - Binoc:0 (current) Add
      - Scope:0 (current) Add
- +Minefield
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