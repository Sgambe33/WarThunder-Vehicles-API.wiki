The API also provides access to localization string to better display vehicles/weapons names. Those files can be directly downloaded from [this repo](https://github.com/Sgambe33/WarThunder-Vehicles-API/tree/main/assets/locales) or accessed by an API request. All game languages are supported. 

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

Since 3.1.0 weaponry localization is available.

### Weapons

Every weapon has a name obviously. Just use their `name` field to retrieve their localized name.

*Example*:

```json
"20mm_shvak_naval_user_cannon": "20 mm ShVAK cannon",
"uk_264gal_drop_tank_1": "Drop tank (264 gal.)",
"jp_navy_rocket_type5_number1_13kg": "Type 5 No.1 Mod.9 rockets",
```

### Ammos
plan
Can be found in the `ammos` JSON field. It refers to the field `name` in each ammo object. For those ammos that have no name (ie. planes ammos) refer to their `type` field.

*Example*:

```json
"356mm_class_b_mk11_he": "14 inch Mk.11 HE",
"120mm_45_3rd_yt_he": "4,7-inch HE",
"57mm_shot_mk5t_hv": "Shot Mk.5 HV"
```

### Ammo types

Can be found in the `ammo_types` JSON field. This field refers to the field that can be found in each ammo object under `type`. Short version present.

*Example*:

```json
"sapbc_flat_nose_tank": "Semi-armor-piercing flat-nosed ballistic capped shell",
"sapbc_flat_nose_tank_short": "SAPBC"
```


### Explosives

Can be found in the `explosives` JSON field. No short or description present.

*Example*:

```json
"aerea_64057": "Aerea 64057",
"ocfol": "OKFOL",
"amatol_tnt": "Amatol and TNT"
```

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
