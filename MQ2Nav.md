# MQ2Nav Setup Guide

**MQ2Nav** is a powerful navigation plugin for MacroQuest that allows players to navigate easily through EverQuest zones with automated pathfinding. Follow this guide to enable MQ2Nav and use it in-game.

## Step 1: Download and Place NavMeshes

1. Download the **NavMeshes** from [this link](https://drive.google.com/file/d/1oRy4zfmMX3BMaKiKvPNTOjuXkqt2B5Zr/view?usp=sharing).
2. Once downloaded, place the `.nav` files into the `MQ2Nav` folder within your MacroQuest directory. The path should look like this:

`MacroQuest\resources\MQ2Nav`

## Step 2: Enable MQ2Nav

1. Load the **MQ2Nav** plugin by entering the following command in-game: `/plugin MQ2Nav`. If using EQBCS, use `/bcaa //plugin MQ2Nav`

2. Confirm that MQ2Nav is loaded. You should see a message indicating that the plugin has successfully loaded. You should also see a window called "MQ2Nav Tools"


## Step 3: Basic MQ2Nav Commands

Once MQ2Nav is enabled, you can use the following commands to navigate, control settings, and interact with the MQ2Nav plugin in-game. Below is a list of essential MQ2Nav commands and their functions.

| Command                    | Description                                                                                                              |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `/nav`                     | Toggles navigation to the current target. If navigation is active, this command will stop it.                            |
| `/nav target`              | Starts navigation to your currently selected target.                                                                     |
| `/nav loc <x> <y> <z>`     | Navigates to specific coordinates. Replace `<x>`, `<y>`, and optionally `<z>` with the desired coordinates.              |
| `/nav stop`                | Stops any active navigation immediately.                                                                                 |
| `/nav pause`               | Pauses navigation, allowing the bot to hold its current position.                                                        |
| `/nav resume`              | Resumes navigation after a pause.                                                                                        |
| `/nav reload`              | Reloads all navigation mesh files, refreshing paths and updates.                                                         |
| `/nav delay <seconds>`     | Sets the delay before navigation starts. Replace `<seconds>` with the delay time in seconds.                             |
| `/nav log <message>`       | Logs a custom message to the MQ2Nav log file, useful for tracking or debugging.                                          |
| `/nav set <option> <value>`| Sets a specific option with a value. Replace `<option>` and `<value>` with the desired configuration option and setting.  |
| `/nav hide`                | Hides the MQ2Nav overlay from view.                                                                                      |
| `/nav ui`                  | Opens the MQ2Nav UI window for advanced configuration and navigation settings.                                           |
| `/nav mapclick`            | Toggles navigation to a point clicked on the in-game map.                                                               |
| `/nav mesh`                | Displays mesh generation options, allowing you to load, build, or manage navigation meshes directly.                     |
| `/nav waypoint <waypoint>` | Creates a new navigation path to the specified waypoint. Replace `<waypoint>` with the desired waypoint name.            |
| `/nav wp <waypoint>`       | A shorthand command for `/nav waypoint <waypoint>` to create a path to the specified waypoint.                           |

### Using MQ2Nav Commands

1. **Start Navigation to Target**
   - To navigate to your current target, use:
     ```
     /nav target
     ```

2. **Navigate to Specific Coordinates**
   - If you have specific coordinates to navigate to, use:
     ```
     /nav loc <x> <y> <z>
     ```
   - Replace `<x>`, `<y>`, and optionally `<z>` with the coordinates.

3. **Create a Navigation Path to a Waypoint**
   - To create a new navigation path to a specific waypoint, use:
     ```
     /nav waypoint <waypoint>
     ```
   - You can also use the shorthand version:
     ```
     /nav wp <waypoint>
     ```
   - Replace `<waypoint>` with the name of the waypoint you want to navigate to.

4. **Pause and Resume Navigation**
   - Pause navigation at any time with:
     ```
     /nav pause
     ```
   - Resume navigation with:
     ```
     /nav resume
     ```

5. **Stop Navigation**
   - To stop navigation immediately, use:
     ```
     /nav stop
     ```

6. **Adjust Navigation Delay**
   - To set a delay before navigation begins, use:
     ```
     /nav delay <seconds>
     ```
   - Replace `<seconds>` with the desired delay time in seconds.

7. **Open Navigation UI**
   - For more detailed configuration and settings, open the navigation UI with:
     ```
     /nav ui
     ```

8. **Reload Navigation Mesh Files**
   - To refresh all loaded navigation mesh files, use:
     ```
     /nav reload
     ```

9. **Toggle Map Click Navigation**
   - You can navigate to a location clicked on the in-game map by toggling this option with:
     ```
     /nav mapclick
     ```

### Additional Notes

- **Mesh Options:** Use `/nav mesh` to access options for loading, building, or managing navigation meshes directly within MQ2Nav.
- **Log Custom Messages:** For debugging or logging, use `/nav log <message>` to write a custom message to the MQ2Nav log file.
- **Hide Overlay:** If you want to hide the navigation overlay, use: /nav hide


## References/Additional Info

- [MQ2Nav Command Reference](https://github.com/brainiac/MQ2Nav/wiki/Command%20Reference)
- [MQ2Nav Screenshots](https://github.com/brainiac/MQ2Nav/wiki/Screenshots)

