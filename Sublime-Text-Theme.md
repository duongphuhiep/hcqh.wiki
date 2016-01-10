# Useful tweak for the default Sublime Text 

Edit the **User Preferences**
`~/.config/sublime-text-3/Packages/User/Preferences.sublime-settings`

```json
{
	"bold_folder_labels": true,
	"fade_fold_buttons": false,
	"highlight_line": true,
	"line_padding_bottom": 3,
	"line_padding_top": 3,
	"scroll_speed": 0
}
```

[Source](http://wesbos.com/sublime-text-5-visual-tweaks/)

If you want more fancy look...

# Apply Material theme to Sublime Text 3

1. Install [package `Material Theme`](https://github.com/equinusocio/material-theme)
2. Install [`Roboto Mono` fonts](http://www.1001freefonts.com/roboto_mono.font)
3. Add to User Setting Preferences

```json
{
	"always_show_minimap_viewport": true,
	"bold_folder_labels": true,
	"color_scheme": "Packages/Material Theme/schemes/Material-Theme-OceanicNext.tmTheme",
	"fade_fold_buttons": false,
	"font_face": "Roboto Mono",
	"font_options":
	[
		"gray_antialias"
	],
	"font_size": 9,
	"highlight_line": true,
	"indent_guide_options":
	[
		"draw_normal",
		"draw_active"
	],
	"line_padding_bottom": 3,
	"line_padding_top": 3,
	"overlay_scroll_bars": "enabled",
	"preview_on_click": false,
	"theme": "Material-Theme.sublime-theme"
}
```

4. Increase font-size in the side bar

 * Command "Browse Package" to open the folder `SublimeText\Data\Packages\User\`
 * Add file `Material-Theme.sublime-theme`

```json
[
    {
        "class": "sidebar_label",
        "font.face":"Roboto Mono",
        "font.size": 12
    }
]
```