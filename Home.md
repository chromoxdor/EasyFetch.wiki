# easyfetch - dashboard for espeasy

## Overview:
The Dashboard consists of different elements with different purposes:

  1. **main-section:** the tasks you have in espeasy are rendered here in tiles. There are a lot of options to customize these.
There are 3 possible categories: 
     1. big-numbers
     2. slider
     3. the rest: buttons and "normal" tiles

  2. **unit-menu:** Here are all the units listed, that are connected via the controller called ESPEasy P2P Networking (https://espeasy.readthedocs.io/en/latest/Controller/C013.html)
     * next to the unitname is the unitnumber.
     * the symbol "⊙" leading the unitname marks the unit wich serves the easyfetch.html 

  3. **unit-name:** the unit-name of the unit that is actual selected. next to it is the signalstrength in dBm of this unit.
     * clicking it enters fullscreen mode on supported browsers

  4. **menu and splitview buttons:** 
     * the left button opens the unit-list 
     * the right button opens the devices-page of the espeasy unit in a splitview for easier dashboard creation (on smartphones it overlays the page instead because of limited space). If long-clicked this button leaves easyfetch and directs to the tools page of the selected unit.

<img width="399" alt="main" src="https://user-images.githubusercontent.com/33860956/158618125-4e73ae1f-a0f7-4cf1-87c2-982e93c036e8.png">

## Creating a Dashboard:

Here you can see the corresponding devices page of the unit: "testesp":
<img width="740" alt="main split" src="https://user-images.githubusercontent.com/33860956/158621473-f1e1525d-5028-4299-9bc5-15b2d6bc7ff9.png">

### Install:

1. Download the fetch.html or better for limited space the fetch.html.gz to your computer. (It is also possible to name it index.htm or index.htm.gz to replace the main page)

2. Use a browser and open your ESPEasy Device at http://<ESP_DEVICE_IP>
   (Note: replace <ESP_DEVICE_IP> with your device's Local IP Address)

3. Go to the "Tools" Tab

4. Select the "Filesystem->File browser" button.

5. Press the "Upload" button.

6. Press the "Browse..." button and select the fetch.html file.

7. Press the "Upload" button.

8. Repeat steps 4-7 for the custom esp.css file if you want a custom css (e.g. darkmode). 
   - the file can be downloaded from here: https://github.com/chromoxdor/espeasy_custom-css
   - choose between dark only, light only and system dependent (auto)mode and and rename the file esp.css!

Use your browser to view the new dashboard: http://<ESP_DEVICE_IP>/fetch.html
You should now see all the ESPEasy device tasks and states.

### Display options overview:
(options are case sensitive!)

**Options via taskname:**

The taskname needs to contain one of these phrases. E.g. 1bigVal, bigVal1, bigVal2, bigValtwo,...

* dButtons
* bigVal / bigValC
* vSlider / nvSlider
* tSlider
* XX

**Options via valuename:**

The valuename needs to contain one of these phrases.

* btnState / btnStateC
* clock / time / uhr / zeit
* date / datum
* year / jahr
* XX

These options needs to be at the and of the valuename:

* Thingspeak (latest value of a field of a public channel ): &< thingspeakchannel >&< field >

* vSlider / nvSlider: ?< min >?< max >?< step >

This options needs to be at the very end and of the valuename:
  (e.g. "iamaslider?0?100?0.5?ms)
* unit of measurement: ?< UM >  




