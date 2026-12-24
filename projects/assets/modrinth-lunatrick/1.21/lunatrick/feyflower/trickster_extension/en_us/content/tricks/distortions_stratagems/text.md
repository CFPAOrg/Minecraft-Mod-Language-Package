```json
{
  "title": "Strands",
  "icon": "minecraft:writable_book"
}
```
Strands are strings of characters representing written text.


This section describes the tricks for operating on strands.

;;;;;

#<trickster:trick id="lunatrick:to_text" />

Converts the given fragment to its textual representation.

;;;;;

#<trickster:trick id="lunatrick:join_text" />

Joins any number of Strands together, end-to-end.

;;;;;

#<trickster:trick id="lunatrick:break_text" />

Breaks a Strand apart into its component Strands.

;;;;;

#<trickster:trick id="lunatrick:substring" />

Cuts a Strand at the specified indices, each cut being before the corresponding character.
Negative indices go backwards from the end.

;;;;;

#<trickster:trick id="lunatrick:find_substring" />

Finds the index in a Strand another Strand occurs at. Returns void if no occurrence is found.

;;;;;

#<trickster:trick id="lunatrick:format_text" />

Paints a Strand the given color and stylizes it according to the diagram on the right.
Any strokes present in the pattern will cause the corresponding formatting to be applied.

;;;;;

![](lunatrick:textures/gui/img/format.png,fit)

*[Interpretation Revision](*trickster:editing@revision&trickster:quote_pattern) should be used on the provided pattern*