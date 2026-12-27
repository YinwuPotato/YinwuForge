# YinwuForge · 自定义锻造

**v1.2.4** · [下载 YinwuForge-1.2.4.jar](https://github.com/YinwuPotato/YinwuForge/releases/download/v1.2.4/YinwuForge-1.2.4.jar) · [最新发布](https://github.com/YinwuPotato/YinwuForge/releases/latest) · Java 21 · Paper / Folia 1.21.8 · [LGPL-3.0](LICENSE)

玩家在锻造祭坛上为装备附加药水效果、强化属性。击杀怪物或挖掘方块可获得浓缩材料，使用 `/yf gui` 查看材料用途。

## v1.2.4 更新 · 锻造材料与界面保护

- 先检查单件装备、核心材料和适用类型，再用装备副本计算结果。未能完成结算时保留输入，正常的锻造失败或装备损毁仍遵循原有规则。
- Shift 点击只会向对应的空输入格移动物品。拖动和双击收集无法取走展示物品。
- 每次打开界面时记录槽位。重载配置后，已打开的界面按原位置归还物品，避免关闭与退出重复返还。

修改过 `forge-gui` 的服主请检查四个槽位是否互不重叠。可用编号为 0–26，编号 4、9、10、11 和 16 由界面占用。默认配置无需调整。

## 快速开始

1. 将 `YinwuForge-1.2.4.jar` 放入 `plugins/` 目录
2. 重启服务器
3. 搭建**锻造祭坛**结构（见下方结构图）
4. 右键祭坛中心（锻造台）→ 打开**锻造GUI**
5. 放入一件装备和对应核心材料，可额外放入概率调整材料。核对显示的概率后点击锻造。

发布包内含 [YinwuPluginLib 1.0.4](https://github.com/YinwuPotato/YinwuPluginLib)，无需单独安装共享库。安装 [YinwuEnchant](https://github.com/YinwuPotato/YinwuEnchant) 后，锻造成功或得到极品时还可附加自定义附魔。

## 锻造祭坛结构

**第一层（底层，必须完整 5×5 才能激活）：**

```
B B B B B      B = 下界合金块（NETHERITE_BLOCK）
B A A A B      C = 锻造台（SMITHING_TABLE，正中心）
B A C A B      A = 占位符，不检测，可放任意方块
B A A A B
B B B B B
```

**第二层（可选，放在锻造台正上方一格 Y+1，形状相同，只有 B 位置生效）：**

每个 B 方块为锻造提供 **成功率 +2%、失败率 −1%**，最多计算 **16 个**（满配 = 成功率 +32%、失败率 −16%）。

> 两层结构与加成数值都在 `config.yml` 的 `altar:` 段可调：
> `center-block`（中心方块）、`base-blocks`（底座方块列表）、`structure-layers`（5×5 布局）、`layer-bonus`（加成）。
> 游戏内也可以让玩家执行 `/yinwuforge help` 看到祭坛搭建提示。

## 功能概览

伤害、攻速、护甲、韧性和挖掘速度使用 `ADD_NUMBER` 修饰符，耐久提升通过增加最大耐久实现。装备说明显示实际攻速和伤害。

| 模块 | 说明 |
|------|------|
| **药水锻造** | 为装备附加药水效果（速度、力量、急迫、抗火等） |
| **属性强化** | 强化装备属性（耐久、伤害、护甲、攻速等） |
| **锻造祭坛** | 自定义多层结构祭坛，搭建后右键打开GUI锻造 |
| **GUI锻造** | 3槽位GUI：装备 + 强化材料 + 概率调整材料 |
| **材料体系** | 30种浓缩材料 + 6大分类 + 药水锻造材料，击杀/挖掘低概率掉落 |
| **材料一览** | `/yinwuforge gui` 查看全部材料的分类、功能与ID |
| **概率调整** | 炼狱/末地/挑战核心，动态调整成功/损坏率 |
| **光柱效果** | 祭坛激活后持续显示粒子光柱 |

强化收益随锻造次数递减。第 1–5 次为 1.5 倍，第 6–10 次为 1 倍，第 11–20 次为 0.7 倍，第 21–40 次为 0.4 倍，之后为 0.2 倍。安装 YinwuEnchant 后，成功和极品的附魔概率分别为 60% 和 90%。

## 命令

| 命令 | 说明 | 权限 |
|------|------|------|
| `/yinwuforge`（别名 `/yf`） | 查看帮助 | `yinwu.forge.use` |
| `/yinwuforge reload` | 重载所有配置 | `yinwu.forge.admin` |
| `/yinwuforge gui` | 打开浓缩材料一览GUI | `yinwu.forge.use` |
| `/yinwuforge give <玩家> potion` | 获取药水锻造材料（锻造奇点） | `yinwu.forge.admin` |
| `/yinwuforge give <玩家> concentrated <id>` | 获取浓缩材料 | `yinwu.forge.admin` |

## 权限

| 权限节点 | 说明 | 默认 |
|----------|------|------|
| `yinwu.forge.use` | 允许使用锻造功能 | 所有人 |
| `yinwu.forge.admin` | 管理员权限（重载/获取材料） | OP |

## 配置

```
plugins/YinwuForge/
├── config.yml          # 主配置（锻造白名单/概率/收益递减/祭坛结构/GUI槽位/属性系数/掉落获取）
└── material.yml        # 材料定义（物品ID、名称、分类、功能）
```

使用 `/yinwuforge reload` 热重载所有配置。

## 架构

```
YinwuForge
├── api/
│   ├── ForgeAPIImpl           # ForgeAPI 服务实现（供其他 Yinwu 插件调用）
│   └── EnchantLink            # 与 YinwuEnchant 的反射桥接（可选联动）
├── manager/
│   ├── ForgeManager           # 锻造核心逻辑（概率/收益递减/属性应用）
│   ├── AltarManager           # 祭坛结构检测、第二层加成与光柱效果
│   ├── ForgeGUI               # 锻造GUI（3输入槽位 + 概率显示 + 预览循环）
│   ├── MaterialGUI            # 浓缩材料一览GUI（/yinwuforge gui）
│   ├── MaterialConfig         # 材料定义加载(material.yml)
│   ├── MaterialDropManager    # 浓缩材料掉落（击杀/挖掘低概率）
│   ├── ConfigManager          # 配置管理器
│   ├── PotionEffectManager    # 药水效果管理（穿戴应用）
│   ├── PotionForgeConfig      # 药水锻造配置
│   ├── AlloyForgeConfig       # 强化锻造配置
│   ├── BaseWeaponStats        # 基础属性数据（伤害/攻速/护甲基础值）
│   ├── AttributeUtil          # 属性修饰符工具
│   ├── EventListener          # 事件监听
│   └── CommandHandler         # 命令处理
├── model/
│   ├── EquipmentData          # 装备锻造数据（PDC 持久化）
│   ├── EquipmentAttributes    # 装备属性数据
│   ├── ForgeAttributes        # 属性常量与默认系数
│   ├── PotionEffectData       # 药水效果数据
│   └── ForgeResult            # 锻造结果枚举
└── YinwuForgePlugin           # 主类
```

## 设计原则

- **Folia First** — 所有调度使用 `RegionScheduler` / `GlobalRegionScheduler` / `EntityScheduler`
- **零 NMS** — 仅依赖 Paper/Folia 公共 API
- **线程安全** — 共享状态使用 `ConcurrentHashMap`
- **Java 21** — 使用 records、switch expressions、pattern matching

## 更新日志

### v1.2.4
- 校验槽位和材料，按当前界面结算锻造并归还余量。

### v1.2.3
- 新增 `MaterialDropManager`：材料掉落管理（击杀怪物 / 挖掘对应方块低概率额外掉落浓缩材料，无需 MythicMobs）
- 同步更新命令处理与配置
- 命令统一、材料一览 GUI、ForgeGUI 美化
- 锻造 lore 显示攻速/伤害**有效值**（原版 tooltip 只显示修饰符原始值）
- 修复下界合金剑基础伤害

### v1.2.2
- lore 显示有效攻速/伤害
- 修复下界合金剑基础伤害

### v1.2.1
- 版本号更新
- README 完善

### v1.2.0
- Folia 调度全面适配
- onDisable() 新增任务取消和监听器解注册
- Java 21, Paper API 1.21+, Folia 兼容

## 从源码构建

使用 JDK 21 和 Maven 3.9，按 Paper API 1.21.8 编译。仓库内的 [父 POM](parent/pom.xml) 管理编译和打包配置。

首次构建，请先将 [YinwuPluginLib 1.0.4](https://github.com/YinwuPotato/YinwuPluginLib) 和它的父 POM 安装到本地 Maven 仓库。已有对应版本时可直接执行第二组命令。

```bash
git clone --branch v1.0.4 --depth 1 https://github.com/YinwuPotato/YinwuPluginLib.git
cd YinwuPluginLib
mvn -N -f parent/pom.xml install
mvn clean install
cd ..

git clone --branch v1.2.4 --depth 1 https://github.com/YinwuPotato/YinwuForge.git
cd YinwuForge
mvn clean package
```

生成的文件为 `target/YinwuForge-1.2.4.jar`。请使用完整 JAR，`original-` 开头的文件不包含运行库。

## 相关链接

- 仓库：[github.com/YinwuPotato/YinwuForge](https://github.com/YinwuPotato/YinwuForge)
- 构建依赖：[YinwuPluginLib](https://github.com/YinwuPotato/YinwuPluginLib)
- 关联：[YinwuRaid](https://github.com/YinwuPotato/YinwuRaid) | [YinwuEnchant](https://github.com/YinwuPotato/YinwuEnchant)
- 作者：Qumingjam（插件内 `plugin.yml` 声明为 `yinwu`）

## 许可证

本项目采用 [GNU LGPL v3](LICENSE)。配套的 GNU GPL v3 全文见 [COPYING](COPYING)。
