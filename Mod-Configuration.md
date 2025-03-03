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
