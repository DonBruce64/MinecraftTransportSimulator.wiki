# Custom Tooltip Backgrounds

Minecraft has the default dark blue background, you can now change this to any custom background you wish.

<img width="690" height="145" alt="image" src="https://github.com/user-attachments/assets/12b9a2b9-d7d6-4b1b-beba-6b240da541bf"/>

You need:
- one border texture
- one background texture
- one .mcmeta file for each texture.

<img width="453" height="136" alt="image" src="https://github.com/user-attachments/assets/dda11739-a736-4b74-9a08-95052e3bfda0" />

A starter set of assets are provided in this zip:

[custom_tooltip_asstes.zip](https://github.com/user-attachments/files/34916726/custom_tooltip_asstes.zip)


## Code:
Put this in the general section of an item:
```json
"general": {
  "tooltipBorder": "textures/guis/tooltip_border.png",
  "tooltipBackground": "textures/guis/tooltip_background.png"
}
```

