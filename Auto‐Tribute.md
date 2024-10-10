# Auto-Tribute

**Auto-Tribute** allows users to conserve tribute points by dynamically activating and deactivating tribute based on specific conditions.

## Tribute Commands

| Command                           | Description                                                                                 |
|-----------------------------------|---------------------------------------------------------------------------------------------|
| /tribute on/off                 | Toggles tribute on or off for all bots.                                                     |
| /tribute on&#124;30m            | Turns tribute on for 30 minutes.                                                            |
| /tribute off&#124;15m           | Turns tribute off after 15 minutes.                                                         |
| /tributezone on/off             | Designates or removes 'tribute zones' where tribute will automatically be toggled on/off.   |

### Examples of Tribute Commands

- **/tribute on or /bc tribute off:** Toggles tribute on or off for all bots.
- **/tribute on&#124;30m:** Activates tribute for 30 minutes.
- **/tribute off&#124;15m:** Deactivates tribute after 15 minutes.
- **/tributezone on:** Sets the current zone as a 'tribute zone' where tribute is automatically activated.
- **/tributezone off:** Removes the current zone from the 'tribute zones' list, disabling automatic tribute activation.

## Automatic Tribute Deactivation

- **Zoning:** Tribute will automatically deactivate when you zone.
- **Idle Time:** Tribute will automatically deactivate if you have been standing idle for 10 minutes or more.

## Additional Notes

- If `/tribute` is not a valid command, add it using:  
  `/alias /tribute /bc tribute`
  
- If you want the **Tribute: [Off]** display to go away from your screen, you can remove it by unloading the HUD plugin:  
  `/plugin mq2hud unload`

**Source:** v5.1 r5 Chance log
