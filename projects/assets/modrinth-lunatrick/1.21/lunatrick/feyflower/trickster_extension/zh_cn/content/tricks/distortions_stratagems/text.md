```json
{
  "title": "字符弦",
  "icon": "minecraft:writable_book"
}
```
字符弦是代表文本、由字符组成的串。


本节介绍了操作字符弦所需的戏法。

;;;;;

#<trickster:trick id="lunatrick:to_text" />

将所给片段转换为其文本表示。

;;;;;

#<trickster:trick id="lunatrick:join_text" />

将任意数量的字符弦头尾依次拼接在一起。

;;;;;

#<trickster:trick id="lunatrick:break_text" />

将字符弦拆解为其组成字符弦。

;;;;;

#<trickster:trick id="lunatrick:substring" />

在所给索引处的字符之前分割字符弦。负索引代表从末尾开始往前计数。

;;;;;

#<trickster:trick id="lunatrick:find_substring" />

在字符弦中查找另一个字符弦的出现位置，返回索引。未找到则返回void。

;;;;;

#<trickster:trick id="lunatrick:format_text" />

用所给颜色为字符弦染色，并按右侧图例设置样式。图案中有相应笔画，即会施加相应样式。

;;;;;

![](lunatrick:textures/gui/img/format.png,fit)

*应当对所给图案使用[释义之修订](*trickster:editing@revision&trickster:quote_pattern)*