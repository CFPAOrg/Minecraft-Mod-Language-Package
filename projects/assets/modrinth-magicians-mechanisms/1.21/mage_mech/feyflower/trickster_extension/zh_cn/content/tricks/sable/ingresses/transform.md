```json
{
  "title": "空间感知",
  "icon": "minecraft:compass",

  "additional_search_terms": [
    "飞行员之辑流",
    "导航员之辑流"
  ]
}
```

*飞弹每时每刻都知道自己在哪里。*


*它知道这一点，是因为它知道自己不在哪里。*


*从自己不在的位置中排除自己在的位置，*

*或是从自己在的位置中排除不在的位置（大减小），*


*它就能得到两者的差，或偏离量。*

;;;;;

脱格结构组成方块的位置可用模长极大的向量代表。


如果想和这些方块交互，那么就能用上这种向量；但对其他用途而言，它们多少有些不顺手。

;;;;;

#<trickster:trick id="trickster:project_position" />

将脱格结构中的位置转换为它当前在空间中的位置。

;;;;;

#<trickster:trick id="trickster:project_direction" />

接受脱格结构中的位置，按其朝向旋转向量。

;;;;;

#<trickster:trick id="mage_mech:get_velocity" />

接受脱格结构中的位置，返回其在过去的二十分之一秒中经历的位移。