# MCM Config
This page explains all MCM config options
![Keybinds MCM Menu](https://github.com/pWn3d1337/Skyrim_SpellHotbar/blob/master/Screenshots/Settings_keybinds.png) _(note: image is from an old version, there are more options now)_

**Troubleshooting**  
if the MCM menu for "Spell Hotbar" does not show up for you try  
`setStage SKI_ConfigManagerInstance 1` and wait a bit. This will tell MCM to reinit the menus.

## Keybinds
#### Skill Bindings
* **Hotbar Skill 1-12**  
Keybindings for the 12 slots. These inputs will be forwarded to the game when not using modifiers.  
[Required] At least some hotkeys must be defined to be able to use the hotbar  

#### Menu Bindings
* **Previous Bar & Next Bar**  
Navigate between different bars while Magic Menu or Inventory is open  
[Optional/Required] Not needed when not using weapon specific bars. Also not needed when you intend to only use the Advanced Binding Menu (see next keybind)

* **Open Binding Menu**  
Open a mouse controlled imgui menu to bind your skills without any keybinds clashing while in the menu.
Key to open must be pressed while Magic Menu or a Inventory Tab valid for SpellHotbar is opened  
[Optional] Not required. Spells can be slotted via Magic Menu and Hotkeys 1-12 too.

#### Modifier Bindings
* **Bar Modifier 1-3**  
Up to 3 modifier keys can be definied to swap the skill set of a bar. Hotkeys 1-12 are NOT forwarded to the game while a modifier is down. (The modifier is forwarded!). This allows to use 1-8 for both vanilla hotkeys and for hotbar by using a modifier like M4 + 1  
[Optional]

* **Dual Casting Modifier**  
Hold this key down to use dual casting when casting from the hotbar. Requires the respective perk and the spell must be able to be dual casted. (There also is a power to toggle dual casting, the icon will also show the current state). This keybind is intended for quick switching, the power for a "permanent" stance.  
[Optional]

* **Show Bar Modifier**  
Hold this key to always show the bar. This overrides the automatic show mode.  
[Optional] Useful when setting bar to show "never" or "combat", but be able to look at it in some situations.

#### Oblivion Mode Bindings
[Optional] Only relevant when using Oblivion Mode

* **Cast Spell**  
Cast the current selected spell

* **Use Potion**  
Drink the current selected potion

* **Show Oblivion Bar Modifier**  
Same as **Show Bar Modifier** but for the small oblivion bar  


## Settings
General configuration options
#### Bar Configuration
* **SpellHotbar Mode**  
set the main behavior of the mod
1. Cast Directly  
   Default behavior, cast spells and powers when pressing their hotkeys
2. Equip  
   Instead of casting directly, spells and powers are equipped. When hand mode is set for a Spell (Left, Right or Dual) this is respected.
3. Oblivion-Style  
 Try to mimic oblivion by setting a spell to a single slot. There is also a potion slot if the keybind is defined. This requires to set keybinds for Oblivion mode. This adds a 2nd bar with 1-3 slots (Spell, Potion, Power) which can be individually positioned. The regular bar is for slotting the skills.

* **Disable Non-Modifier Bar**  
When using Modifier Keybinds (e.g. Shift+1) this can be used to disable the non-modifier bar (just pressing 1). This can be used to avoid key clashes and only used hotbar with the three modifiers. 1-8 for example can then be used as vanilla favorites. The hotbar will also be hidden when no modifier is pressed while this is enabled.

* **Slots per Bar**  
Can be used to reduce the number of slots per bar.  

* **Show HUD Bar**  
Define when the hotbar is shown. Can be overriden by using the "Show Bar Modifier" keybind.

* **Show Bar Text**  
Define when the Name of the bar is displayed, Fade will show it shortly when a switch happens.

* **Show HUD Bar (Vampire Lord)**  
Define when the hotbar is shown while in Vampire Lord form.  

* **Show HUD Bar (Werewolf)**  
Define when the hotbar is shown while in Werewolf form.  
_(NOTE: currently there is no supported Mod that adds switchable powers to Werewolf, leave this to Never)_  

* **Use Default bar when Sheathed**  
Revert to default bar when your weapon is sheathed instead of using the weapon specific bar.  

* **Disable Menu Rendering**  
Hide SpellHotbar in the Magic Menu and Inventory, useful when using the "Advanced Bind Menu" and don't whant the regular one to show up at all.

* **Use Key Icons**  
Instead of text, display keybinds by Icons. This requires ImGui Icons ([Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/114790)). UI theme specific reskins work too. Recommended when using controller buttons.

#### Bar Positioning
* **Layout**  
layout of the bar. 
1. Bar  
Horizontal or Vertical Bar, Blocks are also possible, controlled by "Slots per Row"
2. Circle  
Orient Slots in a circle  
3. Cross  
Layout Slots in a cross or multiple crosses, recommended to use with 4 or 8 slots. 
* **Anchor Point**  
Anchor for positioning, important for transferability of presets between different resolutions 
* **Slot Scale**  
Size multiplier on all Slots  
* **Slot Spacing**  
Spacing between slots  
* **Offset X & Y**   
Bar position offset, dependant on "Anchor Point". Absolute sizes are resolution scaled when saved or exported.  
* **Slots per Row**  
Can be used to create vertical bars or blocks when using "Bar" layout  
* **Circle Radius**  
Radius when using circle layout, unit is size of a slot.  
* **Cross Distance**  
Horizontal distance between crosses when using "cross" Layout. Unit is % of screen size.