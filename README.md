<p align="center">
  <img src="docs/screenshots/webgames-banner.png" alt="Web Games" width="100%">
</p>

<h1 align="center">Web Games</h1>

<p align="center">
  两个零依赖的网页小游戏 · 打开 HTML 就能玩
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-可运行-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Canvas%202D-自绘-F0AF60" alt="Canvas 2D">
  <img src="https://img.shields.io/badge/jQuery-2.1.0-0769AD?logo=jquery&logoColor=white" alt="jQuery">
  <img src="https://img.shields.io/badge/构建-无需构建-3F6C5B" alt="无需构建">
  <img src="https://img.shields.io/badge/Games-2-B03A2E" alt="2 个游戏">
</p>

## 一、这是什么

一个纯静态的网页小游戏合集，没有构建步骤、没有后端依赖，克隆后用浏览器打开 `index.html` 即可游玩。

- **五子棋**：15 × 15 棋盘，Canvas 2D 绘制，玩家执黑与简单评分 AI 对弈
- **2048**：4 × 4 棋盘，方向键操作，合并数字冲高分，支持动画与新游戏

两个游戏都只用原生 HTML / CSS / JavaScript，2048 额外带了一份本地 jQuery，离线可用。

## 二、游戏一览

| 游戏 | 玩法 | 技术 | 入口 | 在线 Demo |
|---|---|---|---|---|
| 五子棋 | 15 × 15，人机对战，五连即胜 | Canvas 2D | `Gobang/index.html` | [在线试玩](https://lrtwjhs.github.io/demo/Gobang) |
| 2048 | 4 × 4，方向键合并，分数累计 | HTML + CSS + jQuery | `web-game-2048/index.html` | [在线试玩](https://lrtwjhs.github.io/demo/2048/) |

## 三、界面

<p align="center">
  <img src="docs/screenshots/gobang.png" alt="五子棋" width="52%">
  <br>
  <sub>Gobang · Canvas 五子棋（人机对战）</sub>
</p>

<p align="center">
  <img src="docs/screenshots/2048.png" alt="2048" width="90%">
  <br>
  <sub>2048 · 方向键操作</sub>
</p>

## 四、玩法与实现

### 五子棋

- 15 × 15 棋盘，格距 30px，棋盘 450 × 450，点击交叉点落子
- 玩家执黑先行，AI 执白；AI 思考约 230ms 后应手
- 棋子用径向渐变绘制，黑子与白子各一套高光方向
- 胜负判定：预先枚举全部 572 组五连，落子后只更新相关组合，五连即弹窗提示并重开
- AI 策略：给每个空点计算「进攻分 + 防守分」，取最高分落子

| 局面 | 进攻权重（AI 自己） | 防守权重（拦截玩家） |
|---|---|---|
| 单子 | 220 | 200 |
| 二连 | 420 | 400 |
| 三连 | 2100 | 2000 |
| 四连 | 20000 | 10000 |

进攻权重略高于防守，有直接成五的机会时 AI 会优先取胜，否则再去堵玩家的活三、冲四。

### 2048

- 4 × 4 棋盘，方向键（← ↑ → ↓）移动，`新游戏` 按钮随时重开
- 每次移动后随机生成一个 2 或 4，合并得分实时显示
- 棋盘用绝对定位的方块拼装，移动与合并由 `animation.js` 驱动
- 无空格且四个方向都无法移动时，弹出 `Game Over` 提示
- jQuery 2.1.0 已放在 `js/` 目录内，断网也能玩

## 五、本地运行

不需要安装依赖，两种方式任选：

```bash
# 方式一：直接双击打开
Gobang/index.html
web-game-2048/index.html

# 方式二：起一个静态服务（推荐，键盘事件更稳定）
python -m http.server 8000
# 浏览器访问 http://localhost:8000/Gobang/
# 以及 http://localhost:8000/web-game-2048/
```

> 2048 使用键盘方向键，打开页面后先点一下页面再操作。

## 六、目录结构

```
WebGames/
├── Gobang/                    五子棋
│   ├── index.html             入口
│   ├── css/style.css          棋盘样式
│   ├── js/script.js           落子、胜负判定与 AI
│   └── images/logo.png        预留水印图
├── web-game-2048/             2048
│   ├── index.html             入口
│   ├── css/2048.css           棋盘与方块样式
│   └── js/
│       ├── jquery-2.1.0.js    本地 jQuery
│       ├── support.js         方块与棋盘基础操作
│       ├── animation.js       移动与合并动画
│       └── main.js            主逻辑、键盘与计分
└── docs/screenshots/          README 展示图
```

## 七、技术要点

- **无构建**：所有文件都是浏览器可直接执行的 HTML / CSS / JS，改完刷新即可
- **Canvas 绘制**：五子棋的棋盘线、棋子、渐变全部在 450 × 450 的画布上完成
- **坐标换算**：点击坐标除以 30 取整映射到 15 × 15 的数组下标
- **增量判胜**：不为每一步全盘扫描，只更新落子点关联的五连组合
- **离线可用**：jQuery 本地化，不依赖 CDN；Demo 之外无需联网

## 八、浏览器兼容

- Chrome / Edge / Firefox / Safari 现代版本均可
- 2048 需要键盘方向键；移动端没有触屏滑动支持
- 五子棋使用鼠标点击，未适配触屏与移动端布局

## 九、更新记录

- **2026-12**：仓库整理为 `WebGames`，补充图文 README 与展示截图
- **2017-08**：五子棋与 2048 首个版本

---

<p align="center">
  <sub>方寸棋盘 · 数字之间 —— © 2017–2026 Lrtwjhs</sub>
</p>
