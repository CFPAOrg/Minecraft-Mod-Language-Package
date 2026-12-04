```json
{
  "title": "道具",
  "icon": "trickster:top_hat"
}
```

这些技巧术能优雅地移动方块和物品。所移动的物体除了装饰之外其实没有什么额外功能。


道具是有效[容器](*trickster:tricks/distortions_stratagems/inventory)。

;;;;;

#<trickster:trick id="lunatrick:create_item_prop" cost="距离 * 0.5G" />

从所给槽位中取物品，或从施法者物品栏中取出符合所给类型的物品，在所给位置处制造物品道具。

;;;;;

#<trickster:trick id="lunatrick:create_block_prop" cost="距离 * 0.5G 或 max(硬度 * 1G, 8G)" />

从所给槽位中取物品，或从施法者物品栏中取出符合所给类型的物品，或取所给位置处已有的方块，在所给位置处制造方块道具。

;;;;;

#<trickster:trick id="lunatrick:set_prop_position" cost="距离^2 * 0.5G" />

将道具移动到所给位置，消耗的叠加方式与[动能之技巧](*trickster:tricks/ploys/entity@trick&trickster:add_velocity#1)一致。

;;;;;

#<trickster:trick id="lunatrick:set_prop_basis" />

复杂的戏法，能设置道具的朝向、尺寸和剪切变换。

;;;;;

传入一个向量时，会将道具旋转至朝向为该向量，并按向量模长均等缩放；会尝试让正面朝上。传入三个向量时，则会设置道具的*基*，各向量分别对应z、y、x列。详细介绍不在本书的范围之内，如有需求可自行寻找外部资料。传入两个向量时和前一种情况一样，两向量分别对应z、y列，x列从前两列推导。