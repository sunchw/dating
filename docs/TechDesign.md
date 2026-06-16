# Let's Dating!

技术架构设计

版本：0.1 MVP

---

# 技术栈

引擎：

Godot 4.6

语言：

GDScript

渲染：

Forward+（开发阶段建议使用 opengl3 以兼容 macOS/Linux；发布时切换 d3d12）

平台：

Windows

---

# 游戏类型

3D

固定俯视角

45度斜视角

---

# 项目结构

res://

docs/

data/

data/

ingredients.json

recipes.json

weapons.json

enemies.json

gate.json

waves.json

assets/

resources/

scenes/

scripts/

---

# 场景结构

Main

├── Environment
├── KitchenArea
├── RestaurantGateArea
├── BattlefieldArea
├── FoodThrower
├── EnemySpawner
├── GameManager
└── UI

---

# 场景目录

scenes/

main/
player/
enemy/
weapon/
defense/
gate/
kitchen/
ui/

---

# 核心系统

GameManager

负责游戏状态管理

---

PlayerSystem

负责移动

交互

拾取

---

IngredientSystem

负责材料生成

管理

---

RecipeSystem

负责配方检测

合成

---

WeaponSystem

负责龙虾塔可生成

投射

伤害

---

EnemySystem

负责AI

寻路

攻击

防御料理啃咬

---

DefenseSystem

负责防御料理部署

阻挡

---

GateSystem

负责餐厅大门生命值

失败判定

---

FoodThrowerSystem

负责投掷设备装填

可投掷食物发射

---

WaveSystem

负责波次生成

---

UpgradeSystem

负责Roguelike升级

---

# 数据驱动

所有配置来自：

ingredients.json

recipes.json

weapons.json

enemies.json

gate.json

waves.json

禁止硬编码

---

# 单例

GameManager

EventBus

---

# 信号

weapon_created

food_thrown

defense_food_destroyed

enemy_dead

wave_complete

restaurant_gate_destroyed
