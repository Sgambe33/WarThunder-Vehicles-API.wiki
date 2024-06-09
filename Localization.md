The API also provides access to localization string to better display vehicles/weapons names. Those files can be directly downloaded from [this repo](https://github.com/Sgambe33/WarThunder-Vehicles-API/tree/main/assets/locales) or accessed by and API request. All game languages are supported. 

# Vehicles localization

Vehicles'names can be found in the `vehicles` section and are separated in two categories:
- `_short`: Contains the short name of the vehicle.
- `_extended`: Contains the full length name of the vehicle.

*Example*: 
```json
"a_10a_early_short": "A-10A",
"a_10a_early_extended": "A-10A Thunderbolt II (Early)",
```

# Modifications localization

Modifications'strings are instead in the `modifications` section and again separated in two categories:
- `mod_name_here`: Contains the short name of the modification.
- `_desc`: Contains the description of the modification.

*Example*:
```json
"manual_ship_extinguisher": "Fire Division",
"manual_ship_extinguisher_desc": "Fire division training allows fire extinguishing to a naval vessel more quickly",
```


# Weaponry localization

*Work in progress*

# Presets localization 

Presets identifiers returned by this API DO NOT have a localization string. To get a readable name you will have to access the weapons in them and write like `4x 500kg bombs`, no other way.

# Unreadable chars?

You may have noticed that some symbols/chars are unreadable or non standard chars. This is because those chars are actually special symbols that represent things like captured vehicles or in-game icons. To be able to display those, you will need to use the same font that WT uses, it can be found in the same folder of the [localization files](https://github.com/Sgambe33/WarThunder-Vehicles-API/tree/main/assets/locales) under the name `wt_symbols.ttf`.

*Example*:

```json
"a-35b_short": "▄A-35B",
"a6m2_zero_usa_short": "▃A6M2",
"b_25j_30_vvs_ussr_short": "▂B-25J-30",
```

will become:

![image](https://github.com/Sgambe33/WarThunder-Vehicles-API/assets/80386324/329b663c-6012-4a4a-8c4e-5e53ecb38c82)
