The sandbox lets you run missions with added controls for the GM.
### Quick Start
Once you've put scenario_09_sandbox.lua, sandbox_library.lua and sandbox_science_database.lua in the scripts folder of your Empty Epsilon installation, launch Empty Epsilon and click the Start server button. On the next screen select the Sandbox scenario (you'll need to scroll down a bit) and click the Start scenario button. On the next screen, click the left arrow on the left end of the 6/5 player crew widget, then click the Game master button followed by the Ready button near the bottom right of the screen. You're now on the game master (GM) screen where most of your interaction with the sandbox scenario takes place (assuming you're the GM). The sandbox has added a bunch of custom buttons just under the Pause button and the faction widget. At the top of the list is the +Initial Set Up button. The rest of the label tells you the version of the sandbox you're running. The sandbox uses the following convention for button labels: 
* If the first character is a plus sign ("+"), then the button brings up another set of buttons.
* If the first character is a minus sign ("-"), then the button takes you back to a previous set of buttons.
Click the +Initial Set Up button. In the next set of buttons, click the +Start Region button. In the next set of buttons, click the +Player Spawn Point button. In the next set of buttons, you'll see several region names. The sector of the named station in the region is in parentheses on the label. An asterisk indicates the current option (Icarus in this case). Click the Icarus (F5)* button.

Now we want to spawn a player ship. Click the -Setup button. In the next set of buttons, click the +Player ships 0 button. The zero indicates how many player ships are active. In the next set of buttons, click the +Spawn button. Between the buttons labeled --Active Ships-- are the list of player ships currently active. These are all custom player ships set up for use in the sandbox. You can spawn stock player ships, as well if you prefer. If you click the --Active Ships-- button, you will get a list of scrapped ships. These represent ships that have deployed and then been destroyed. Salvage operations often bring these ships back into the game, so feel free to spawn a custom player ship from the list of scrapped ships.

Once you've spawned a player ship you are ready to go. If you're still trying to get started quickly, I suggest you spawn some enemies. Notice the two circles around the player ship. The inner circle is their short range radar range, the outer circle is their long range radar range. You should know that when the player docks with Icarus station, they will automatically get a 10 unit range increase to their long range radar range. Do the following to spawn enemies: -Player Ship > -Main > +Spawn Ship(s) > +Spawn Fleet > Spawn. You'll notice that the Spawn button changes into a >Spawn< button. This means that the GM screen is waiting for you to click on the screen to tell the sandbox the location of the enemies you want to spawn. Click outside of the player's sensor range. By default the sandbox spawns a fleet that is relatively comparable to the present player ships. The current default behavior for enemy ships spawned using this method is to stand their ground. If you're done spawning enemies, click the >Spawn< button to disable the GM Click mode. To make the newly spawned ships act more threatening, select them (I recommend a box drag). Then you can either click the Roaming button near the bottom right of the screen or you can right click near Icarus station. Roaming tells the enemy ships to pick the nearest target and start attacking. The right click near Icarus tells them to fly to where you clicked, attacking any convenient enemy along the way.

# Summary By Button Label
Buttons with an asterisk at the end of the label indicate a selected option.
## +Initial Set Up
- +Start Region
  - +Player Spawn Point
    - Icarus (F5)*
    - Kentar (R17)
    - Eris (WIP) work in progress, not available
    - Astron (U33)
    - Lafrina (T93)
    - Teresh (K44)
    - Santa Containment (J41)
  - +Terrain
    - Icarus (F5)*
    - Kentar (R17)
    - Eris (WIP) work in progress, not available
    - Astron (U33)
    - Lafrina (T93)
    - Teresh (K44)
    - Santa Containment (J41)
    - Add Kentar Whirlpool
    - Add Wormhole Tour
    - Tknolg Base
- +Player Ships (number of player ships)
  - +Tweak Player
    - +Engineering
      - +Coolant
        - Add 1.0 coolant
        - Remove 1.0 coolant
        - 1.0 (current) - 0.5 (increment) = 0.5 (result after click)
        - 1.0 (current) + 0.5 (increment) = 1.5 (result after click)
      - +Repair Crew
        - Add repair crew
        - Remove repair crew 
      - +Max System
        - +Select Player
        - +Reactor 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Beam 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Missile 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Maneuver 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Impulse 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Warp 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Jump 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Front Shield 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
        - +Rear Shield 1.00 (current)
          - V From 1.00 (current) to 0.95 (result after click)
      - +Beam heat/energy
        - Beam Heat +
        - Beam Heat -
        - Beam Energy +
        - Beam Energy _ 
      - shields degrade
      - shields regen
      - bleed energy
      - restore energy
    - +Relay
      - +Cargo
        - +Remove Cargo (requires that you select a player ship)
          - List of buttons: one for each cargo type on board the selected player ship
        - +Add Mineral (requires that you select a player ship)
          - List of buttons: one for each cargo of type mineral (dilithium, tritanium, gold, etc.)
        - +Add Component (requires that you select a player ship)
          - List of buttons: one for each component type cargo (circuit, filament, impulse, etc.)
      - +Reputation (requires that you select a player ship)
          - Add one rep 50 (current rep)
          - Add five rep 50 (current rep)
          - Add ten rep 50 (current rep)
          - Del one rep 50 (current rep)
          - Del five rep 50 (current rep)
          - Del ten rep 50 (current rep)
      - +Waypoint
          - Add Waypoint (uses GM click mode)
    - +Player Message
      - +Console Message
        - +Select Msg Obj (select object and put message in unscanned description field, recommend using an asteroid)
        - +Change Msg Obj
        - +Select Player
        - +Send to console (select a console from the button list to send the message to)
          - Helm
          - Weapons
          - Engineering
          - Science
          - Relay
          - Tactical
          - Operations
          - Engineering Plus
          - Strategic Map
          - Power Management
          - Damage Control
          - Ship Log
          - Database
      - +Ship Log Message
        - +Src:Unknown (label after colon indicates the message source to be communicated)
          - Unknown
          - +Input
            - +Sel Src Msg Obj(select an object and put the source of the message in the unscanned description field)
            - +Chg Src Msg Obj
          - List of buttons with station names in the area (alphabetic order)
        - +Select Msg Obj (select object and put message in unscanned description field, recommend using an asteroid)
        - +Change Msg Obj
        - +pShip:All
          - List of buttons: one for each player ship plus "All" for all the player ships
        - +Color:Magenta (information after colon indicates the color of the message to be placed in the ship log)
          - List of buttons: one for each available color
        - Preview
        - Send
      - +Hail Message
        - +Source
          - List of buttons: one for each station in the area
        - +Select Msg Obj (select object and put message in unscanned description field, recommend using an asteroid)
        - +Change Msg Obj
        - +pShip:All
          - List of buttons: one for each player ship plus "All" for all the player ships
        - Preview
        - Send
    - get hacked status
    - +Sensors
      - 1.0 (current) LRS ^ -> 1.1 (result after click)
      - 1.0 (current) LRS V -> 0.9 (result after click)
  - +Spawn
    - Ship Button Info (explains label on ship buttons)
    - --Active Ships-- (clicking swaps to scrapped ships list)
    - List of buttons: one for each active custom player ship
    - --Active Ships-- (clicking swaps to scrapped ships list)
    - --Scrapped Ships-- (clicking swaps to active ships list)
    - List of buttons: one for each scrapped player ship
    - --Scrapped Ships-- (clicking swaps to active ships list)
  - +Teleport Players
    - To Icarus
    - To Kentar
    - To Lafrina
    - To Astron
- +Wormholes
  - +Icarus to default
    - Default*
    - Kentar
- +Zones
  - +Add Zone
    - +Red
      - List of buttons: one for each available color
    - +Via Object
      - Sector
      - Small Square
    - +Via Click
      - +Rectangle W5 x H5* (width 5, height 5, asterisk indicates rectangle selected)
        - Wider 5 (current) -> 6 (result after click)
        - Narrower 5 (current) -> 4 (result after click)
        - Taller 5 (current) -> 6 (result after click)
        - Shorter 5 (current) -> 4 (result after click)
      - +Polygon 3
        - More 3 (current) -> 4 (result after click - number of points)
      - Put Rect Zone (if rectangle selected)
      - Set First Point (if polygon selected)
  - +Delete Zone (if a zone is present)
    - zone identifying label (click to delete identified zone)
    - Select Next Zone (click to select next zone in list for deletion)
- +Warn (Y/N) (Ship/NoShip) (0/5/10/20/30U) (D)
  - Warning On*
  - Warning Off
  - Ship Type On*
  - Ship Type Off
  - +Proximity 30U Dflt
## +Spawn Ship(s)
## +Order Fleet
## +Order Ship
## +Artifacts
## +Tweak Terrain
## +Countdown Timer
## +Custom
## +End Session
