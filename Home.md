# easyfetch - dashboard for espeasy

## Overview:
Easyfetch is a alternative dashboard for espeasy. It was created to have a quick and relatively simple way of visualizing data and interacting with the hardware (buttons & slider) in a browser. Especially where no bigger infrastructure like a homeautomation server is needed (the ability to write complex rules in espeasy and the ability of communication between the nodes via a simple p2p-network can often make a full blown home automation system unnecessary).

The Dashboard consists of different elements with different purposes:

  1. **main-section:** the tasks you have in espeasy are rendered here in tiles. There are a lot of options to customize these

  2. **unit-menu:** Here are all the units listed, that are connected via the controller called ESPEasy P2P Networking (https://espeasy.readthedocs.io/en/latest/Controller/C013.html)
     * next to the unitname is the unitnumber.
     * the symbol "⊙" leading the unitname marks the unit wich serves the easyfetch.html 

  3. **unit-name:** the unit-name of the unit that is actual selected. next to it is the signalstrength in dBm of this unit.
     * clicking it enters fullscreen mode on supported browsers

  4. **menu and splitview buttons:** * the left button opens the unit-list 
     * the right button opens the devices-page of the espeasy unit in a splitview for easier dashboard creation (on smartphones it overlays the page instead because of limited space). If long-clicked this button leaves easyfetch and directs to the tools page of the selected unit.

<img width="399" alt="main" src="https://user-images.githubusercontent.com/33860956/158618125-4e73ae1f-a0f7-4cf1-87c2-982e93c036e8.png">
