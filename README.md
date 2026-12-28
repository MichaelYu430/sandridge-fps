# Operation Sandstorm · 沙岭

**[▶ 点这里直接玩 / Play in your browser](https://michaelyu430.github.io/sandridge-fps/)**

![沙岭中路 / Mid on Sandridge](images/hero.jpg)

打开网页就能玩的 5v5 爆破战术射击游戏。你和四名机器人队友一队，在沙漠小镇里攻守两个炸弹点，先赢 13 回合获胜。

A 5v5 bomb-defusal shooter that runs in the browser. You and four bots fight five others over two bomb sites. First to 13 rounds wins. [English below](#english).

## 游戏介绍

- **进攻方（T）** 把炸弹带进 A 点或 B 点安放，再守住 40 秒直到引爆。
- **防守方（CT）** 守到两分钟结束，或拆除炸弹。徒手 10 秒，带拆弹钳 5 秒。
- **竞技模式** 用每回合赚到的钱买装备。活下来保留装备，阵亡重置。每 12 回合交换攻守。
- **步枪练习** 固定 AK-47 或 M4A1，不用买枪，适合第一次玩。
- 34 种枪，高爆、闪光和烟雾三种投掷物，一张约 100 × 96 米的原创地图。

这是单人游戏，其余九人都是机器人，目前不能联机。

| A 点 | B 点 | 地道 |
|---|---|---|
| ![A 点](images/site-a.jpg) | ![B 点](images/site-b.jpg) | ![地道](images/tunnel.jpg) |

## 操作

| 按键 | 动作 |
|---|---|
| W A S D、鼠标 | 移动、瞄准 |
| 左键、右键、R | 开火、开镜、换弹 |
| Shift、Ctrl、空格 | 静步、蹲下、跳跃 |
| B | 购买 |
| 长按 E | 安放或拆除炸弹 |
| 1、2、3 | 主武器、手枪、刀 |
| 5、6、7 | 高爆、闪光、烟雾 |
| Tab、Esc | 战绩、暂停 |

停稳再开枪：站住时子弹打向准星，跑动时会散开。

## 运行要求

需要电脑、键盘和鼠标，以及支持 WebGL 2 的浏览器，建议用新版 Chrome 或 Edge。首次加载约 13 MB。不用安装或注册。

## English

- **Attackers (T)** plant the bomb at site A or B and protect it for 40 seconds.
- **Defenders (CT)** hold until the two-minute clock runs out, or defuse the bomb: 10 seconds by hand, 5 with a kit.
- **竞技模式 (Competitive)**, the first tab, has an economy. Earn money, buy gear, and keep it if you survive. Teams swap every 12 rounds.
- **步枪练习 (Rifle practice)**, the second tab, gives you a fixed rifle and no buying.
- 34 guns, three kinds of grenade and one original map.

This is a single-player game against bots; there is no online multiplayer yet. In-game text is in Chinese.

**Controls:** WASD to move, mouse to aim and fire, right mouse to scope, R to reload, B to buy, hold E to plant or defuse, Shift to walk, Ctrl to crouch, Space to jump, 1–3 and 5–7 to switch weapons and grenades.

**Requirements:** a computer with a keyboard and mouse, and a browser with WebGL 2, such as a current Chrome or Edge.

## 技术与素材 / Technology and credits

JavaScript、[Three.js](https://threejs.org/)、WebGL 2 和 Web Audio。地图、人物、武器和音效为本项目原创，声音由程序合成。

字体为 Anton 和 Barlow Condensed。部分墙面、地面和木材使用 [Poly Haven](https://polyhaven.com/license) 的 CC0 材质。第三方许可证见 [licenses](licenses/)。

独立制作的原创游戏，与其他游戏或其发行商没有关联。An independent, original game, not affiliated with any other game or publisher.

## 开源协议 / License

本项目的原创代码采用 [Apache License 2.0](LICENSE)。原创美术、模型、音效和截图等游戏素材保留所有权利。第三方库、字体和材质各自遵循原有许可。详见 [NOTICE](NOTICE)。

The [Apache License 2.0](LICENSE) covers only the project's original code. All rights are reserved for original game assets, including artwork, models, sound effects and screenshots. Third-party libraries, fonts and textures retain their respective licenses. See [NOTICE](NOTICE).
