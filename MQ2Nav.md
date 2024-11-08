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

After enabling MQ2Nav, you can use the following basic commands in-game to navigate and adjust the plugin settings:

| Command               | Description                                                                                  |
|-----------------------|----------------------------------------------------------------------------------------------|
| `/nav`                | Toggles navigation to the current target.                                                    |
| `/nav stop`           | Stops any current navigation.                                                                |
| `/nav reload`         | Reloads all navigation mesh files.                                                           |
| `/nav target`         | Starts navigation to the currently selected target.                                          |
| `/nav loc y x z`        | Navigates to specific coordinates (replace `x` and `y` with the desired coordinates).        |
| `/nav hide`           | Hides the MQ2Nav overlay.                                                                    |
| `/nav ui`             | Opens the MQ2Nav UI window for more advanced options.                                        |

## Step 4: Creating Useful MQ2Nav Hotkeys

For quicker navigation, you can create hotkeys for commonly used MQ2Nav commands. Below are some examples of useful hotkeys:

### Example Hotkeys

1. **Navigate to Target**
- **Purpose:** Automatically navigate to your current target.
- **Command:**
  ```
  /nav target
  ```
2. **Stop Navigation**
- **Purpose:** Immediately stop any ongoing navigation.
- **Command:**
  ```
  /nav stop
  ```
3. **Navigate to Specific Location**
- **Purpose:** Navigate to a specified set of coordinates (replace `x` and `y` with actual values).
- **Command:**
  ```
  /nav loc x y
  ```
4. **Toggle Navigation UI**
- **Purpose:** Quickly access the MQ2Nav UI for advanced settings.
- **Command:**
  ```
  /nav ui
  ```

## Additional Notes

- Reload navigation files anytime you add new or altered NavMeshes by using `/nav reload`.

By following these steps, you’ll have MQ2Nav set up and ready to assist you with navigating EverQuest zones efficiently.


Other helpful info: https://www.redguides.com/wiki/MQ2Nav
 
