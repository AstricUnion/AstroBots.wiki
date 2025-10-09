# 🪖 AstroTrooper
Small and accurate, very useful in closed area
![AstroTrooper in-game](https://github.com/AstricUnion/AstroBots/blob/main/assets/astrotrooper.jpg?raw=true)

> [!TIP]
> To use it, you just need to copy this code in your chip:
>```lua
> --@include https://github.com/AstricUnion/AstroBots/raw/refs/heads/main/projects/astrotrooper.lua as astro
> require("astro")
>```

> [!WARNING]
> To use full power of this chip, you need this rights: `entity.applyDamage`, `entity.setVelocity`, `game.blastDamage`

> [!IMPORTANT]
> Chip requires `sf_props_burstmax 5`

## ⌨️ Controls
* **WASD** - Movement
* **Shift and space** - Move down or up
* **CTRL** - Sprint
* **LMB** - Shoot with blasters
* **RMB** - Dash

## 🪄 Abilities
### Blasters
Has an 8 ammo (4 per blaster). Takes 50 damage. Blaster reload takes 0.5 seconds
<details>
<summary>Demo</summary>

![Blasters in game](https://github.com/AstricUnion/AstroBots/blob/main/assets/astrotrooper_blasters.gif?raw=true)

</details>

### Dash
Has cooldown 3 seconds. Takes 50 damage per tick to entity in front of AstroTrooper
<details>
<summary>Demo</summary>

![Dash in game](https://github.com/AstricUnion/AstroBots/blob/main/assets/astrotrooper_dash.gif?raw=true)

</details>


***
`AstroTrooper, designed by Ratyuha`
