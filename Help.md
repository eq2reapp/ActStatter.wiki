# ACT Statter Plugin Help

## Setup
If you're a DarqUI patreon, this plugin can work with some extra data from the UI. Please refer to the [Setup with DarqUI](Help#setup-with-darqui) section (below). 

Otherwise, there's still a lot you can do!

1. Click the `Statter` tab inside the `Plugins` tab
2. Add a couple of stats to start (eg. Fervor, Potency) by clicking the `+` button and selecting the desired stat (the game supports up to 15)
![image](https://github.com/eq2reapp/ActStatter/assets/93482228/191d7528-3164-4220-a61d-27dc7eab71cf)

### Usage
1. Create a macro in-game that includes the command `/do_file_commands statter.txt`
    * Every time you run this macro, your selected stats will be dumped to the log and parsed -- so use this macro as often as you would like to parse your stats
    * You may want to add the macro step to a temp buff or other frequently used spell to track your stats without having to click the macro manually
    * Using this macro will spam up your chat window (using the chat category _"Command"_), so you may want to redirect the output to a chat window that does not contain any other useful info.    
![image](https://github.com/eq2reapp/ActStatter/assets/93482228/24c7f055-d302-4119-95e4-2c845a1a3d19)

2. After combat, you should now be able to right-click on an encounter in ACT, and select `View Encounter Stats` at the bottom of the menu

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/4bc5613a-7cb1-4551-abe6-e3415563ce14)

3. This will open a window where you can see the stats that you selected in the initial setup

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/eb730be8-ef61-4518-a24e-6a36c39c2b18)

4. Click on a stat to see it graphed over the duration of the encounter
5. If you mouse-over the graph, it will show you the time and stat value at the mouse's position. Clicking inside the graph will "pin" values by drawing a line each time you click. Right-clicking will remove them.
6. The grey area on the graph represents the average over the duration of the encounter (if selected).
7. You can also graph your Encounter DPS or HPS if desired, and change the smoothness/peakiness of the graph to better see spikes and overall trends.

## Setup with DarqUI

~~_At the time this guide was written, the Stat Monitor feature to log stats to a chat channel is a DarqUI Patreon only feature._~~

1. You may want to create a new chat channel dedicated to logging the stats (they can be quite spammy!), especially if you will be sharing the channel with friends to compare stats. Then you can hide that channel in a chat tab you don't have to look at :)
2. Open the in-game DarqUI Stat Monitor configuration window, and setup a number of stats
3. For each stat, ensure that the `Log stat` checkbox is checked, and the `Channel` is where you want that output

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/8901b49c-a67b-4625-9769-edd38064802a)

### Usage with DarqUI
That's it! You should now be able to open the encounter stats window, as above, and all of your in-game configured stats should show up.

Also, if you have friends logging into the same chat channel, their stats should also show up (if they're using the DarqUI setup)! You may highlight multiple players in the left-side list now, and select the same stat to compare in the graph.

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/c7cd165f-334b-4dac-a020-37283cd0736c)
