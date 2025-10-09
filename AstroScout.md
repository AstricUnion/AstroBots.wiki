# 🔎 AstroScout
Very powerful, has an arms and a Berserk mode
![AstroScout in-game](https://github.com/AstricUnion/AstroBots/blob/main/assets/astroscout.jpg?raw=true)

> [!TIP]
> To use it, you just need to copy this code in your chip:
>```lua
> --@include https://github.com/AstricUnion/AstroBots/raw/refs/heads/main/projects/astroscout.lua as astro
> require("astro")
>```

> [!WARNING]
> To use full power of this chip, you need this rights: `entity.applyDamage`, `entity.setVelocity`, `game.blastDamage`

> [!IMPORTANT]
> Chip requires `sf_props_burstmax 9`

## ⌨️ Controls
* **WASD** - Movement
* **Shift and space** - Move down and up
* **CTRL** - Sprint
* **R** - Laser
* **LMB** - Punch
* **RMB** - Claw-strike
* **F** - Berserk mode
* **Wheel** - Block
* **G** - Dash

## 🪄 Abilities
### Laser
Has a 6 seconds charge. Can be activated in any time
<details>
<summary>Demo</summary>

![Laser in action](https://github.com/AstricUnion/AstroBots/blob/main/assets/laser.gif?raw=true)

</details>

### Punch
Weak punch, takes 350 damage

### Claw-strike
Claw-strike takes 600 damage and heals 15% from taked damage

### Berserk

> [!IMPORTANT]
> To activate Berserk mode, you should receive a 3200 damage. Berserk is given for 12 seconds

Berserk mode gives multipliers to
* Damage (150%)
* Speed (120%)
* Attack radius (120%)

### Dash
Has cooldown 3 seconds after stop. Beats with its claws for 1200 damage to entity in front of AstroScout

### Block
Absorbs 60% of damage to AstroScout, but fills Berserk bar by 120% of this damage

***
`AstroScout, designed by Ratyuha`
