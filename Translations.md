## Translating mod texts
SpellHotbar 2 supports translations, this is done in two parts.

* **`Interface\Translations\SpellHotbar_ENGLISH.txt`**: translates MCM, vanilla game translation mechanics  
 Other languages provided are just copies of english so the game loads them, actual translation is up to the community. File encoding ist UTF-16 LE BOM.

* **`SKSE\Plugins\SpellHotbar\localization\translation.txt`**: translates the SKSE plugin, format is UTF-8.  
Just Replace (or override with mod manager) with a translated version.

## Supporting other encodings with font:  
Replace `font_text.ttf` in **`SKSE\Plugins\SpellHotbar\fonts`**  
To support other glyph ranges they need to be passed to imgui during font construction, this is done by naming the file
`font_text-<glyph_range>.ttf`  
`glyph_range` can be one of the following:
  * chinese
  * cyrillic
  * greek
  * japanese
  * korean
  * thai
  * vietnamese  

The first matching file will be loaded, so if you want to load `font_text-chinese.ttf`, the original `font_text.ttf` must be removed!