---
navigation:
  parent: index.md
  title: 终端设置
  icon: myotus_upgrade_card
  position: 10
categories:
  - myotus features
---

# 终端设置

Myotus为AE2的`终端设置`界面新增了标签页，内含若干简单设置。与Myotus有关模组的设置也可在此修改。
<FloatingImage  src="../assets/myotus_tab.png" align="right"/>

## 选项

<Translate key="gui.myotus.checkbox.show_upgrade_panel_button" bold="true" />用于设置终端侧栏是否显示“显示Myotus终端升级面板”按钮。

在Minecraft 1.21.1和26.1.2中，<Translate key="gui.myotus.checkbox.show_view_cell_slots" bold="true" />能显示和隐藏终端升级面板中第二列的AE2显示元件槽位。面板会根据终端的可见行数显示最多5行，滚动即可查看其余槽位。当一列滚动至最后一个槽位时，该列保持不动，另一列仍可继续滚动。

在Minecraft 1.20.1中，AE2直接管理显示元件槽位，因此该设置已禁用。


## 按键设置
该界面中的按键设置于Minecraft的按键设置同步。默认情况下，终端按键仅会在打开终端时生效。
## 打开终端设置

按键：<KeyBind id="key.myotus.open.terminal_setting" />

打开终端设置界面，Myotus标签页就在该界面中。

## 打开/关闭终端升级面板

按键：<KeyBind id="key.myotus.toggle.upgrade_terminal_panel" />

直接在终端界面中打开或关闭Myotus终端升级界面。
