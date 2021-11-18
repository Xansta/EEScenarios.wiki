These buttons generally cover things you do at the start of a session. The main exception is the tweak player button under player ships. You may use that more than just at the start of the session.

[[images/InitialSetUp.png]]
# +Start Region
You mainly pick your region here. The sandbox has a skeleton universe consisting of one Human Navy station from each region. Having different regions lightens the load on the server, making for smoother game play. Having a skeleton universe allows for communication across the entire universe. The stations selected from each region can communicate with the player ships (call for help, coordinate, provide role play color, etc.). This can be initiated by the GM or a Relay officer.

## +Player Spawn Point

The player spawn point picks the region and the location in that region where a player ship is spawned. The regions are named after the Human Navy Station in the region that is also in the skeletal portion of the universe. The sector provided is where that station is located - often in the center of the region, but not always.

As more regions are added, the player spawn point and the terrain button sections will likely be reorganized into a hierarchy.

  - Icarus (F5)*
  - Kentar (R17)
  - Eris (WIP) work in progress, not available
  - Astron (U33)
  - Lafrina (T93)
  - Teresh (K44)
  - Santa Containment (J41)

## +Terrain

These buttons let you add or remove regions as necessary. There are times when a session covers more than one region. Use the Terrain buttons to toggle in or out regions. The jump corridor between stations does region to region transfers semi-automatically. 
  - Icarus (F5)*
  - Kentar (R17)
  - Eris (WIP) work in progress, not available
  - Astron (U33)
  - Lafrina (T93)
  - Teresh (K44)
  - Santa Containment (J41)
  - Add Kentar Whirlpool

The Kentar whirlpool toggle was added to give the GM the ability to remove it. It's got a large number of moving asteroids. The number of asteroids combined with their motion can burden the server. The button lets the GM take it out or put it in as necessary.
  - Add Wormhole Tour

These wormholes take the users through four very distant points around the map. They're supposed to be transitory in the story line, so the toggle button was added
  - Tknolg Base

T'k'nol'gut is a recurring alien character. He's been an outlaw, nuisance and savior. This buttons lets you place his research facility wherever the GM desires.

# +Player Ships 0
- +Tweak Player
  - +Engineering
    - +Coolant
      - Add 1.0 coolant
      - Remove 1.0 coolant
      - 1.0 (current) - 0.5 (decrement) = 0.5 (result after click)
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
# +Wormholes
- +Icarus to default
  - Default*
  - Kentar
# +Zones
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
# +Warn Y Ship 30U D
- Warning On*
- Warning Off
- Ship Type On*
- Ship Type Off
- +Proximity 30U Dflt
  - Default 30U
  - Zero
  - 5U
  - 10U
  - 20U
  - 30U