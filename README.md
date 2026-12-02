# Galbot Robots

Galbot humanoid robot USD assets.

## Gallery

<div align="center">

|                                                                     | | |
|:-------------------------------------------------------------------:|:---:|:---:|
|  <img src=".images/galbot_zero.png" alt="Galbot Zero" width="300">  | <img src=".images/galbot_one.png" alt="Galbot One" width="300"> | <img src=".images/galbot_one_charlie.png" alt="Galbot One Charlie" width="300"> |
|          **Galbot Zero**<br>`Zero/Galbot_Zero.usda`          | **Galbot One**<br>`One/Galbot_One.usda` | **Galbot One Charlie**<br>`Robot=galbot_charlie` |
| <img src=".images/galbot_fox.png" alt="Galbot Foxtrot" width="300"> | <img src=".images/galbot_golf.png" alt="Galbot Golf" width="300"> | <img src=".images/galbot_s1.png" alt="Galbot S1" width="300"> |
|           **Galbot Foxtrot**<br>`Robot=galbot_foxtrot`            | **Galbot Golf**<br>`Robot=galbot_golf` | **Galbot S1**<br>`S1/Galbot_S1.usda` |

</div>

## Setup

```bash
cd FaSim-Isaac/robots/
git submodule init humanoid/Galbot/
git submodule update humanoid/Galbot/
```

## Models

| 资产 | 入口 | 变体 / 场景 |
|---|---|---|
| Zero | `Zero/Galbot_Zero.usda` | `Zero/env/fiveages.usda` |
| One | `One/Galbot_One.usda` | `Robot=galbot_one`；`One/env/One/fiveages.usda` |
| One Charlie | `One/Galbot_One.usda` | `Robot=galbot_charlie`；`One/env/Charlie/fiveages.usda` |
| Foxtrot | `G1/Galbot_G1.usda` | `Robot=galbot_foxtrot`；`G1/env/Foxtrot/fiveages.usda` |
| Golf | `G1/Galbot_G1.usda` | `Robot=galbot_golf`；`G1/env/Golf/fiveages.usda` |
| S1 | `S1/Galbot_S1.usda` | `S1/env/fiveages.usda` |
