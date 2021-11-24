[[images/OrderShip.png]]  
Artifacts sort of fill in for a variety or purposes.
# +Drop Point  
Drop points cover anything where the ship needs a marker to go do something.  
## +Escape Pod  
An escape pod simulates a tiny container with one or more life forms in it that escaped from some predicament like their ship being destroyed. Clicking the +Escape Pod button brings up options associated with escape pods.  
### +At Click  
This button determines where the escape pod will be created. In older versions of Empty Epsilon, Lua did not have access to the point where the mouse is clicked. Now that a GM click is available, the most convenient method of placing an Escape pod is via the next mouse click. Clicking this button will let you choose an alternative method. The button text indicates the option selected.  
- At Click*  
The default. Escape pod will be placed where you click the mouse after entering the GM click mode via the Place Pod button.  
- Associated  
The escape pod will be placed relative to the object selected. If you've selected a black hole, you'll get two additional buttons: Near radius but safe and Edge but in danger. If you select a wormhole, you'll get two additional buttons under the Place Pod button: Near radius but outside and Edge but inside. For other object types, it will simply be placed an appropriate distance from the selected object.
- Near To  
You can set the angle and the distance from the selected object via buttons after the Place Pod button
### Place Pod  
If you've selected the "At Click" method for placing the escape pod (which is the default), you will enter the GM click mode. The text of the button changes to >Place Pod<. The next click will place an escape pod. Clicking the button again exits the GM click mode. Don't forget to exit or you may end up with more escape pods than you want.  

As part of the escape pod placement process, the player ships will receive a message on Relay stating that the pod coordinates have been saved and are ready for Engineering and Helm to transport. Relay will also have a button on their screen labeled "Pod Telemetry." When the Relay officer clicks this button, they will get a message which lists the pod or pods and the sector in which they are located. The engineer will also get one button per pod labeled something like "Prepare to get Pod1C." The Engineer will need to click the button(s) to prepare the transporters to retrieve the pods. When Helm intersects the escape pod, Relay will get a message stating that the pod has been retrieved. It costs 50 energy to retrieve the pod. The Relay message also indicates the amount of space available for any more pods and says that the pods can be unloaded at any friendly station. Relay's Inventory button should list any cargo along with any retrieved escape pods along with an indication of available space. Clicking the Inventory button places this data in the ship's log in yellow. Each player ship has a different capacity for escape pods and cargo. The next time the player ship docks with a friendly station, Relay should be able to unload any pods retrieved by clicking the "Unload retrieved escape pods" button.
- Near radius but safe  
This button only appears if associated to a black hole. The pod will be close to the edge of the black hole but not within the influence of the gravity well.  
- Edge but in danger  
This button only appears if associated to a black hole. The pod will be placed such that it's just within the influence of the black hole and will require some fancy flying on the part of Helm to retrieve it.  
- Near radius but outside  
This button only appears if associated to a wormhole. This means the pod will be placed just outside of the influence of the wormhole.  
- Edge but inside  
This button only appears if associated to a wormhole. The pod will be placed just within the influence of the wormhole, thus Helm will have to move quickly if the desire is to retrieve the escape pod before it enters the wormhole.  
- +90 Degrees  
These three buttons (+x Degrees, +y Units and Create at x Deg, yU) only appear if "Near To" has been selected. The +x Degrees button lets you select the angle from the selected object where you want to spawn the artifact (escape pod in this case).
  - 0
  - 45
  - 90*
  - 135
  - 180
  - 225
  - 270
  - 315
- +30 Units  
This button lets you specify the distance from the selected object where you want to spawn the artifact (escape pod in this case).  
  - .5U
  - 1U
  - 2U
  - 3U
  - 5U
  - 10U
  - 20U
  - 30U*
- Create at 90 Deg, 30U  
The text on this button indicates the selections made on the previous two buttons. Deg is short for degrees and U means units. Clicking this button will create the artifact (escape pod in this case) at the designated position relative to the object selected.  
## +Marine Point  
Setting a marine point simulates the coordination necessary to transport a team of marines. The two options are to drop marines or extract marines. The idea is to role play getting close to a target at the designated artifact location to transport marines on or from a nearby object. You should also know that crew are cross trained. This means that one of the repair crew in Engineering will be on the marine team when they are dropped, so the engineer will get a message stating that one repair crew has joined the marine team when the marines are deployed. Similarly, when the marines are extracted, the repair crew count will go up by one. 
### Drop marines*  
Clicking this button sets the drop point action of the drop point to be placed to drop marines. An asterisk at the end of the text indicates the selection.  
### Extract marines  
Clicking this button sets the drop point action of the drop point to be placed to extract marines. An asterisk at the end of the text would indicate the selection.  
### +At Click  
This button determines where the marine drop point will be created. In older versions of Empty Epsilon, Lua did not have access to the point where the mouse is clicked. Now that a GM click is available, the most convenient method of placing a marine drop point is via the next mouse click. Clicking this button will let you choose an alternative method. The button text indicates the option selected.  
- At Click*
The default. Marine drop point will be placed where you click the mouse after entering the GM click mode via the Set Marine Point button.  
- Associated  
The marine drop point will be placed relative to the object selected. Additionally, if the object selected is a station or a ship, the station or ship call sign will be in the Science scan of the drop point. Also, when the drop action occurs, the station or ship call sign will be part of the successful completion message in the ship's log.
- Near To  
You can set the angle and the distance from the selected object via buttons after clicking the Set Marine Point button.  
### Set Marine Point  
If you've selected the At Click placement method, clicking this button will enter the GM click mode. The next click will place the marine point at that location. Exit the GM click mode by clicking the button again. If you forget to exit, you may accidentally end up with an extra marine drop point. If you chose an alternative placement method, clicking this button will place the marine drop point as configured.
## +Engineer Point  
Setting an engineer point simulates the coordination necessary to transport a team of engineers. The two options are to drop engineers or extract engineers. The idea is to role play getting close to a target at the designated artifact location to transport engineers on or from a nearby object. You should also know that crew are cross trained. This means that one of the repair crew in Engineering will be on the engineering team when they are dropped, so the engineer will get a message that one of the repair crew is on the engineering team when the engineers are deployed. Similarly, when the engineers are extracted, the repair crew count will go up by one. 
### Drop engineers*  
Clicking this button sets the drop point action of the drop point to be placed to drop engineers. An asterisk at the end of the text indicates the selection.  
### Extract engineers  
Clicking this button sets the drop point action of the drop point to be placed to extract engineers. An asterisk at the end of the text would indicate the selection.  
### +At Click  
This button determines where the engineering drop point will be created. In older versions of Empty Epsilon, Lua did not have access to the point where the mouse is clicked. Now that a GM click is available, the most convenient method of placing an engineering drop point is via the next mouse click. Clicking this button will let you choose an alternative method. The button text indicates the option selected.  
- At Click*  
The default. Engineering drop point will be placed where you click the mouse after entering the GM click mode via the Set Engineer Point button.  
- Associated  
The engineering drop point will be placed relative to the object selected. Additionally, if the object selected is a station or a ship, the station or ship call sign will be in the Science scan of the drop point. Also, when the drop action occurs, the station or ship call sign will be part of the successful completion message in the ship's log.
- Near To  
You can set the angle and the distance from the selected object via buttons after clicking the Set Engineer Point button.  
### Set Engineer Point  
If you've selected the At Click placement method, clicking this button will enter the GM click mode. The next click will place the engineering drop point at that location. Exit the GM click mode by clicking the button again. If you forget to exit, you may accidentally end up with an extra engineering drop point. If you chose an alternative placement method, clicking this button will place the engineering drop point as configured.
## +Medical Team Point
    - Drop Medical Team*
    - Extract medical team
    - +At Click
      - At Click*
      - Associated
      - Near To
    Set Medic Point
  - +Custom Supply
    - Info: Label (switches between Label, Stock and Scan)
    - +Missiles N1E1M2H4 (the information after the missiles part of the label tells the maximum number for each type of missile)
      - +Nuke 1-1 (numbers represent range of the number of nukes to be placed in the supply drop)
        - Min 1 (current) - 1 (decrement) = 0 (result after click)
        - Min 1 (current) + 1 (increment) = 2 (result after click)
        - Max 1 (current) - 1 (decrement) = 0 (result after click)
        - Max 1 (current) + 1 (increment) = 2 (result after click)
      - +EMP 1-1 (range of EMPs to be provided)
        - Min 1 (current) - 1 (decrement) = 0 (result after click)
        - Min 1 (current) + 1 (increment) = 2 (result after click)
        - Max 1 (current) - 1 (decrement) = 0 (result after click)
        - Max 1 (current) + 1 (increment) = 2 (result after click)
      - +Mine 2-2 (range of mines)
        - Min 2 (current) - 1 (decrement) = 1 (result after click)
        - Min 2 (current) + 1 (increment) = 3 (result after click)
        - Max 2 (current) - 1 (decrement) = 1 (result after click)
        - Max 2 (current) + 1 (increment) = 3 (result after click)
      - +Homing 4-4 (range of homing missiles)
        - Min 4 (current) - 1 (decrement) = 3 (result after click)
        - Min 4 (current) + 1 (increment) = 5 (result after click)
        - Max 4 (current) - 1 (decrement) = 3 (result after click)
        - Max 4 (current) + 1 (increment) = 5 (result after click)
      - +HVLI 0-0 (range of HVLI)
        - Min 0 (current) + 1 (increment) = 1 (result after click)
        - Max 0 (current) + 1 (increment) = 1 (result after click)
    - +Energy 500-500 (numbers represent the range of energy to be put in the supply drop)
      - Min 500 (current) - 100 (decrement) = 400 (result after click)
      - Min 500 (current) + 100 (increment) = 600 (result after click)
      - Max 500 (current) - 100 (decrement) = 400 (result after click)
      - Max 500 (current) + 100 (increment) = 600 (result after click)
    - +Repair Crew 0-0 (numbers = range of robotic repair crew on supply drop)
      - Min 0 (current) + 1 (increment) = 1 (result after click)
      - Max 0 (current) + 1 (increment) = 1 (result after click)
    - +Coolant 0-0 (range of coolant)
      - Min 0 (current) + 1 (increment) = 1 (result after click)
      - Max 0 (current) + 1 (increment) = 1 (result after click)
    - +Probes (range of probes)
      - Min 0 (current) + 1 (increment) = 1 (result after click)
      - Max 0 (current) + 1 (increment) = 1 (result after click)
    - +Armor (range of hull repair)
      - Min 0 (current) + 1 (increment) = 1 (result after click)
      - Max 0 (current) + 1 (increment) = 1 (result after click)
    - +At Click
      - At Click*
      - Near To
    - Set Supply Drop
  - +Attach to NPS
    - +Select drop point
      - List of buttons: One for each of the three nearest CpuShips. Label: Attach to (CpuShip call sign)
  - +Detach
    - +Select Drop Point (only appears if drop point not already selected)
  - Artifact To Pod
- +Scan Clue
  - +Unscanned Desc
    - List of buttons providing unscanned description options
  - +Scanned Desc
    - +None
      - List of buttons with options for the first part of the scanned description
    - +None
      - List of buttons with options for the second part of the scanned description
    - +None
      - List of buttons with options for the third part of the scanned description
    - +None
      - List of buttons with options for the fourth part of the scanned description
    - +None
      - List of buttons with options for the fifth part of the scanned description
  - Show Descriptions
  - +Scan Complex: 1
    - Complexity: 1*
    - Complexity: 2
    - Complexity: 3
    - Complexity: 4
  - +Scan Depth: 1
    - Depth: 1*
    - Depth: 2
    - Depth: 3
    - Depth: 4
    - Depth: 5
    - Depth: 6
    - Depth: 7
    - Depth: 8
  - Unretrievable (toggle between Unretrievable and Retrievable - label shows current state)
  - Expiring (toggle between Expiring and Non-Expiring - label shows current state)
  - +At Click
    - At Click*
    - Near To
  - Place Scan Clue
- +Sensor Jammer
  - 60 (current) Jam Range ^ -> 61 (result after click)
  - 60 (current) Jam Range V -> 59 (result after click)
  - 60 (current) Jam Power ^ -> 61 (result after click)
  - 60 (current) Jam Power V -> 59 (result after click)
  - +Scan Complex: 3
    - 3 Up to 4
    - 3 Down to 2
  - +Scan Depth: 3
    - 3 Up to 4
    - 3 Down to 2
  - Jam Power Percentage (toggle between jam power percentage and jam power units)
  - Place Sensor Jammer
- +Select Artifact (once an artifact is selected, the following buttons appear)
- +Set Model
  - +Normal
    - artifact1
    - artifact2
    - artifact3
    - artifact4
    - artifact5
    - artifact6
    - artifact7
    - artifact8
  - +Utility
    - SensorBuoyMKI
    - SensorBuoyMKII
    - SensorBuoyMKIII
    - ammo_box
    - shield_generator
  - +Station
    - space_station_4
    - space_station_3
    - space_station_2
    - space_station_1
  - +Ship
    - +Misc
      - Player Fighter
      - Adv. Striker
      - Tug
      - space_frigate_6
      - Missile Cruiser
    - +Battleships
      - Atlantis X23
      - battleship_destroyer_2_upgraded
      - Blockade Runner
      - Gunship
      - Player Cruiser
      - Battlestation
    - +Ktlitans
      - Ktlitan Fighter
      - Ktlitan Breaker
      - Ktlitan Worker
      - Ktlitan Drone
      - Ktlitan Feeder
      - Ktlitan Scout
      - Ktlitan Destroyer
      - Ktlitan Queen
    - +Small Frigates
      - small_frigate_1
      - small_frigate_2
      - Strikeship
      - Karnack
      - Nirvana R5
    - +Color Groups
      - +Adlers
        - Adder MK4
        - Adder MK7
        - AdlerLongRangeScoutGrey
        - Adder MK6
        - AdlerLongRangeScoutWhite
        - Adder MK5
      - +Atlas
        - AtlasHeavyFighterBlue
        - AtlasHeavyFighterGreen
        - AtlasHeavyFighterGrey
        - Phobos M3
        - AtlasHeavyFighterWhite
        - Phobos T3
      - +Lindworms
        - ZX-Lindworm
        - LindwurmFighterGreen
        - LindwurmFighterGrey
        - LindwurnFighterRed
        - LindwurmFighterWhite
        - WX-Lindworm
      - +Wespe Scouts
        - WespeScoutBlue
        - WespeScoutGreen
        - WespeScoutGrey
        - MU52 Hornet
        - WespeScoutWhite
        - MT52 Hornet
      - +Corvettes
        - +Heavy
          - HeavyCorvetteBlue
          - Hathcock
          - HeavyCorvetteGrey
          - Piranha F12
          - HeavyCorvetteWhite
          - Storm
        - +Laser
          - LaserCorvetteBlue
          - Maverick
          - LaserCorvetteGrey
          - Crucible
          - LaserCorvetteWhite
          - LaserCorvetteYellow
        - +Light
          - LightCorvetteBlue
          - LightCorvetteGreen
          - Flavia
          - Repulse
          - LightCorvetteWhite
          - LightCorvetteYellow
        - +Mine Layer
          - MineLayerCorvetteBlue
          - MineLayerCorvetteGreen
          - MineLayerCorvetteGrey
          - MineLayerCorvetteRed
          - MineLayerCorvetteWhite
          - MineLayerCorvetteYellow
        - +Missile
          - MissileCorvetteBlue
          - Ranus U
          - MissileCorvetteGrey
          - MissileCorvetteRed
          - MissileCorvetteWhite
          - MissileCorvetteYellow
        - +Multigun
          - MultiGunCorvetteBlue
          - MultiGunCorvetteGreen
          - MultiGunCorvetteGrey
          - MultiGunCorvetteRed
          - MultiGunCorvetteWhite
          - MultiGunCorvetteYellow
    - +Transports
      - Personnel Freighter 1
      - Personnel Freighter 2
      - Personnel Freighter 3
      - Personnel Freighter 4
      - Personnel Freighter 5
      - Goods Freighter 1
      - Goods Freighter 2
      - Goods Freighter 3
      - Goods Freighter 4
      - Goods Freighter 5
      - Garbage Freighter 1
      - Garbage Freighter 2
      - Garbage Freighter 3
      - Garbage Freighter 4
      - Garbage Freighter 5
      - Equipment Freighter 1
      - Equipment Freighter 2
      - Equipment Freighter 3
      - Equipment Freighter 4
      - Equipment Freighter 5
      - Fuel Freighter 1
      - Fuel Freighter 2
      - Fuel Freighter 3
      - Fuel Freighter 4
      - Fuel Freighter 5
- +Set Spin
  - Spin 0.5
  - Spin 1.0
  - Spin 1.5
  - Spin 2.0
  - Spin 2.5
  - Spin 3.0
- +Set Signature
  - +Biological 0.00
    - 0.00 (current) add .1 (increment) -> 0.10 (result after click)
    - 0.00 (current) add .01 (increment) -> 0.01 (result after click)
  - +Electrical 0.50
    - 0.50 (current) add .1 (increment) -> 0.60 (result after click)
    - 0.50 (current) add .01 (increment) -> 0.51 (result after click)
    - 0.50 (current) del .1 (decrement) -> 0.40 (result after click)
    - 0.50 (current) del .01 (decrement) -> 0.49 (result after click)
  - +Gravitational 1.00
    - 1.00 (current) del .1 (decrement) -> 0.90 (result after click)
    - 1.00 (current) del .01 (decrement) -> 0.99 (result after click)
- Make retrievable
- Make unretrievable
- Explode Sel Artifact