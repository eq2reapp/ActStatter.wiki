# ACT Statter Plugin Help

## Setup
1. Click the new `Statter` tab inside the `Plugins` tab
2. Add a couple of stats to start (eg. Fervor, Potency) by clicking the `+` button and selecting the desired stat (the game supports up to 15)

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/7154fc89-a1df-49bd-bf49-976d6bcb1921)

## Usage
1. Create a macro in-game that includes the command `/do_file_commands statter.txt`
    * Every time you run this macro, your selected stats will be dumped to the log and parsed -- so use this macro as often as you would like to parse your stats
    * You may want to add the macro step to a temp buff or other frequently used spell to track your stats without having to click the macro manually
    * Using this macro will spam up your chat window (using the chat category _"Command"_), so you may want to redirect the output to a chat window that does not contain any other useful info.

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/6a83c57c-69c4-4e95-8c80-416fa9e6fc05)

2. After combat, you should now be able to right-click on an encounter in ACT, and select `View Encounter Stats` at the bottom of the menu

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/4bc5613a-7cb1-4551-abe6-e3415563ce14)

3. This will open a window where you can see the stats that you selected in the initial setup

![image](https://github.com/eq2reapp/ActStatter/assets/93482228/a0fca60b-5272-4820-a2ae-77f03bff4ae7)

4. Click on a stat to see it graphed over the duration of the encounter
5. If you mouse-over the graph, it will show you the time and stat value at the mouse's position. Clicking inside the graph will "pin" values by drawing a line each time you click. Right-clicking will remove them.
6. The grey area on the graph represents the average over the duration of the encounter (if selected).
7. You can also graph your Encounter DPS or HPS if desired, and change the smoothness/peakiness of the graph to better see spikes and overall trends.



