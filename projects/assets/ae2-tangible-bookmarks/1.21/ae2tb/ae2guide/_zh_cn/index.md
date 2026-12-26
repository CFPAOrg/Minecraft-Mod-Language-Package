---
navigation:
  title: "AE2 Tangible Bookmarks"
  position: 80
---

# AE2 Tangible Bookmarks

AE2 Tangible Bookmarks能将物品管理器模组（JEI/EMI/REI）的书签和AE2的终端连接起来。

使用AE2终端时，点击JEI、EMI、REI中的书签/收藏物品，即可直接向网络请求它们，无需再在终端搜索栏内输入对应名称。

## 物品
- <ItemImage id="ae2tb:terminal_bookmark_interact_card"/>[终端书签交互卡](terminal_bookmark_interact_card.md)

## 操作

打开支持的ME终端后，将鼠标指向物品书签：

- 中键：取出一个物品。
- Shift + 中键：取出一组物品。
- Ctrl + 中键：打开自动合成请求。

所有支持的配方查看器共用AE2TB的按键设置，可在Minecraft的控制菜单或AE2TB终端配置页中修改。

这些操作以物品堆叠为基础。即便能显示流体或自定义AE资源的库存量，也不一定能直接取出该资源。

## 配置

默认情况下，书签交互和库存量显示都需要在终端升级槽中安装终端书签交互卡。将`ae2tb-common.toml`中的`upgrade.QoL`设为`true`可取消此要求。

可在`ae2tb-client.toml`中的`display.showBookmarkAmounts`或在AE2TB终端配置页中开关库存量显示。将`ae2tb-common.toml`中的`performance.enableBookmarkAmountCounting`设为`false`可停用库存量查询。这些库存量设置不影响物品交互。

在同一配置页启用**在物品列表中显示AE库存量**，或将`display.showIngredientListAmounts`设为`true`，即可在JEI/EMI的普通物品列表中显示ME库存量。此选项默认关闭，且与书签库存量显示独立。它只改变显示，不会将书签操作扩展到普通物品列表。通用的库存量查询设置能同时控制两边的显示。

打开所支持终端的菜单后，在配方查看器界面旁也会显示库存量。GuideME页面中不显示库存量。

JEI支持物品和流体库存量；自定义资源需要兼容的AE2 JEI集成转换器。EMI使用已注册的AE2转换器。REI仅支持可转换为物品堆叠的书签项。
