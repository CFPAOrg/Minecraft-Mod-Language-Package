---
navigation:
  parent: index.md
  title: Terminal Settings
  icon: myotus_upgrade_card
  position: 10
categories:
  - myotus features
---

# Terminal Settings

Myotus adds a tab for simple settings to the AE2 `Terminal Settings` screen.
Settings for Myotus-related mods can also be managed here.
<FloatingImage  src="../assets/myotus_tab.png" align="right"/>

## Options

<Translate key="gui.myotus.checkbox.show_upgrade_panel_button" bold="true" /> controls whether the terminal toolbar shows the button that opens the Myotus Terminal Upgrade Panel.

On Minecraft 1.21.1 and 26.1.2, <Translate key="gui.myotus.checkbox.show_view_cell_slots" bold="true" /> shows or hides the second column of AE2 View Cell slots in the Terminal Upgrade Panel.
The panel matches the number of visible terminal rows, up to five. Scroll to reach additional slots. Once a column reaches its last page, it stays in place while the other column continues scrolling.

On Minecraft 1.20.1, AE2 manages View Cell slots directly, so this setting is disabled.


## Key Settings
The key settings configured on this page are synchronized with Minecraft's key mappings.  
By default, terminal key settings only work while a terminal is open.
## Open Terminal Settings

Key: <KeyBind id="key.myotus.open.terminal_setting" />

Opens the terminal settings screen that includes the Myotus tab.

## Toggle Terminal Upgrade Panel

Key: <KeyBind id="key.myotus.toggle.upgrade_terminal_panel" />

Opens or closes the Myotus Terminal Upgrade Panel from a terminal screen.
