# Galbot Robots

Galbot humanoid robot USD assets.

## Gallery

<div align="center">

|                                                                     | | |
|:-------------------------------------------------------------------:|:---:|:---:|
|  <img src=".images/galbot_zero.png" alt="Galbot Zero" width="300">  | <img src=".images/galbot_one.png" alt="Galbot One" width="300"> | <img src=".images/galbot_one_charlie.png" alt="Galbot One Charlie" width="300"> |
|          **Galbot Zero**<br>`Zero/Galbot_Zero.usda`          | **Galbot One**<br>`Galbot_One/Galbot_One.usda` | **Galbot One Charlie**<br>`Galbot_One` arms variant |
| <img src=".images/galbot_fox.png" alt="Galbot Foxtrot" width="300"> | <img src=".images/galbot_golf.png" alt="Galbot Golf" width="300"> | <img src=".images/galbot_s1.png" alt="Galbot S1" width="300"> |
|           **Galbot Foxtrot**<br>`Galbot_G1` head variant            | **Galbot Golf**<br>`Galbot_G1` head variant | **Galbot S1**<br>`S1/Galbot_S1.usda` |

</div>

## Setup

```bash
cd FaSim-Isaac/robots/
git submodule init humanoid/Galbot/
git submodule update humanoid/Galbot/
```

## New assets

这些是从旧 USD 去掉相机后，用 Asset Transformer 得到的素体，再接上夹爪、库相机和 `ROS=fiveages`。

| 资产 | 入口 | 说明 |
|---|---|---|
| One / Charlie | `galbot_one/galbot_one.usda` | `Robot=galbot_one` 或 `galbot_charlie` 钉住对应双臂。默认 Hitbot。底盘全向图在身体里 |
| Foxtrot | `galbot_g1/galbot_g1.usda` | `Robot=foxtrot` |
| Golf | `galbot_g1/galbot_g1.usda` | `Robot=golf`，场景 `galbot_g1/env/Golf/fiveages.usda` |
| S1 | `S1/Galbot_S1.usda` | 舵轮用 `SwerveController`，轮心和关节名写在图上 |
| Zero | `Zero/Galbot_Zero.usda` | 臂复用 `RM75`。`ROS=fiveages` 走进程内运控，底盘差速图保持 `ROS=full` |

场景：各目录 `env/fiveages.usda`。One 另有 `env/fiveages_charlie.usda`。

## Models

- **Galbot Zero**: `Zero/Galbot_Zero.usda`
- **Galbot One**: `Galbot_One/Galbot_One.usda`
- **Galbot One Charlie**: `Galbot_One` with `Galbot_Charlie_Arms`
- **Galbot Foxtrot**: `Galbot_G1` with `Head_Foxtrot`
- **Galbot Golf**: `Galbot_G1` with `Head_Golf`
- **Galbot S1**: `S1/Galbot_S1.usda`
