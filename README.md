# 🍣 盘盘算 · Sushiro Calculator

<p align="center">
  <strong>专为寿司郎爱好者打造的高颜值、轻量级移动端消费计数器与账单生成工具</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v5.1.0-crimson.svg?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/Pure_Frontend-HTML5%20%7C%20CSS3%20%7C%20JS-green.svg?style=flat-square" alt="Tech">
  <img src="https://img.shields.io/badge/Style-Minimalist_Sushiro_Red-crimson.svg?style=flat-square" alt="Style">
</p>

---

## 📖 项目简介

**盘盘算 (Sushiro Calculator)** 是一款纯前端单文件（Single-file）驱动的日料/寿司盘消费计算工具。告别用餐时心算金额的繁琐，随时记录各色盘子数量与非盘单点菜品，支持分人 AA 核算与优惠折算，并提供充满趣味的食客画像、高清账单导出与丰富的移动端微交互。

在线使用：[panpansuan.netlify.app](https://panpansuan.netlify.app)

作者：スシロー-vision · `@jory` 个人计数工具。

---

## ✨ 核心特性

- 📱 **专为移动端单手握持设计**：采用上 3 下 2 的对称网格排布，大尺寸触控区域，点击盘子即刻计数（`+1`），操作极为流畅。
- 🧮 **分人独立 AA 核算**：
  - 用餐人数步进器动态增减人数，共同碟数与共同单点自动平摊。
  - 单点项目可指定归属人（共同平摊或 1号 / 2号 / 3号…独享），独享单点仅计入对应人员账单；人数减少时，超出范围的归属自动回退为共同平摊。
  - 每人应付按整单实际折扣比例折算，汇总区以分人金额卡片实时呈现公共均摊与各自实付。
- 🎟️ **优惠与代金券折算**：
  - 四档结算模式一键切换：无优惠、生日 88 折（`×0.88`）、代金券、优惠券。
  - 团购代金券支持自定义单张面值、购券实付与用券张数，券内额度按购券折扣率计费（如 `100抵88` 折算为 `8.8折`），超出面值部分按原价累加，并显示折算明细与剩余券额。
  - 普通优惠券支持立减金额（¥）与折扣力度（折）两种类型；账单同步呈现餐前原价小计、优惠方式与拆分明细。
- 🎨 **极简生红风格**：
  - 高可读性极简功能主义界面：中性灰白基底、`1px` 细线边框、等宽数字对齐（`tabular-nums`）。
  - 主要操作按钮采用寿司郎标志性生红色（浅色 `#D7000F` / 深色 `#E60012`），支持右上角一键手动切换深色/浅色模式。
- 📳 **触觉反馈**：
  - 分级震动反馈（`navigator.vibrate`），点按、确认与彩蛋触发各有不同震感节奏。
  - **Web Audio 点击补偿**：在限制原生震动 API 的环境下，以低频正弦点击音营造按键触感。
- 🧾 **纯原生 Canvas 高清账单导出**：
  - 零外链依赖，浏览器原生 Canvas 2D 离线绘制高清消费账单 PNG（含分人 AA 明细与优惠拆分），图片配色跟随当前深色/浅色主题。
  - 生成后展示图片预览层，适配微信与手机浏览器长按直接保存至相册。
- 🎭 **趣味动态评价与彩蛋系统**：
  - **单品专属 Emoji 飘升**：点按各色盘子仅在点击坐标处弹出一颗对应的日料食物 Emoji。
  - **账单瀑布喷泉**：打开账单弹窗瞬间，从屏幕底部喷涌出美食与欢庆 Emoji。
  - **食客画像评价**：结合吃碟配比与优惠方式生成幽默评价（黑碟 VIP、代金券精打细算、生日快乐翻倍等）。
  - **百元彩蛋（Easter Egg）**：单次消费总额超过 **¥100.00** 时，账单动画完毕后屏幕正中央将爆出超大 🐷 Emoji 与趣味提示弹窗。

---

## 🏷️ 官方计费规则预设

| 碟色标识 | 官方单价 | 对应经典菜式示例 |
| :---: | :---: | :--- |
| **白碟** | ¥8.00 | 玉子烧、经典寿司、小军舰 |
| **红碟** | ¥10.00 | 三文鱼、甜虾、熟章鱼 |
| **银碟** | ¥15.00 | 帆立贝、刺身寿司、天妇罗虾 |
| **黄碟** | ¥20.00 | 红楚蟹、优质单品、小食拼盘 |
| **黑碟** | ¥28.00 | 特选金枪鱼大腹、黑毛和牛、极品厚切 |

*注：支持在“单点项目”区域自定义追加非盘装餐品（拉面、茶碗蒸、炸鸡、甜品等）及对应价格，并可指定归属人（共同平摊或某位用餐人独享）。*

---

## 🚀 快速上手与运行

本项目为**纯单文件架构（Single-file Application）**，无任何前端构建工具要求（No Node.js / Webpack / Vite needed），随时随地双击即可运行。

### 1. 在线使用（推荐）
直接访问 [panpansuan.netlify.app](https://panpansuan.netlify.app)，仓库 `main` 分支更新后由 Netlify 自动部署，无需安装。

### 2. 本地运行
直接克隆或下载仓库：
```bash
git clone https://github.com/jory925/Panpansuan-Sushiro-Plate-Calculator.git
cd Panpansuan-Sushiro-Plate-Calculator
```
双击 `index.html`，即可在任何主流桌面或移动端浏览器中秒开使用（零外链依赖，离线亦可运行）。

### 3. 手机端便捷使用方案
- **方法一（添加到主屏幕）**：用手机浏览器打开在线地址，点击分享按钮并选择**“添加到主屏幕”**，即可作为独立 Web App 随用随开。
- **方法二（微信/聊天传输）**：将 `index.html` 文件发送到手机微信或文件传输助手，直接打开即可使用。

---

## 🛠️ 技术架构

- **核心语言**：HTML5、现代 CSS3 (Custom Properties, Flexbox, Grid, CSS Animations)、原生 ES6+ JavaScript。
- **第三方外链库**：无。账单图片由浏览器原生 Canvas 2D 离线绘制，整站零外链依赖。
- **设备 API 集成**：
  - `navigator.vibrate` (W3C Vibration API)
  - `window.AudioContext` / `webkitAudioContext` (Web Audio API)
  - Canvas 2D (`canvas.toDataURL`) 账单图片生成

---

## 📂 项目结构

```text
.
├── index.html                 # 完整核心应用（单文件包含所有样式与交互逻辑）
├── CHANGELOG.md               # 历史版本演进记录
├── README.md                  # 项目使用与说明文档
└── 22385fa1a51c5813a961c1e22a2336eb.txt  # 微信部署验证文件
```

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源，欢迎自由学习、分享与个人使用。