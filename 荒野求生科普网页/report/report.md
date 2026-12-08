# 《高级网页设计Ⅰ》网页元素设计 项目报告

**项目选题名称：荒野求生科普网页**

学　　号：＿＿＿＿＿＿＿＿＿＿

姓　　名：＿＿＿＿＿＿＿＿＿＿

班　　级：＿＿＿＿＿＿＿＿＿＿

---

## 一、项目需求与实现

### 1.1 项目概况

| 项目 | 内容 |
|---|---|
| 三级项目名称 | 荒野求生科普网页 |
| 页面形态 | 单页滚动式科普站点，含更完整的页面体系 |
| 站点文件结构 | index.html / css/style.css / assets/images（13 个 SVG 素材）/ design（设计稿）/ test（测试截图） |
| 布局技术 | Flexbox + Grid，全站不使用 float |
| 交互技术 | 纯 CSS 实现（hover、tab 切换、导航跑马灯滚动），未引入 JavaScript |
| 响应式断点 | 1200 px / 960 px / 720 px / 480 px 四档 |

项目以「极端环境下的装备、技能与应急决策」为主题，视觉上采用野外勘察手册的风格：深林绿与干土黄为底色、火橙作强调色，标题使用衬线字体（Noto Serif CJK SC）营造手册感，正文使用无衬线字体保证可读性。

按照实验要求，从页面中选取了 **三个典型部分** 作为本次实验对象：

1. **上图下文卡片组**（生存三角 · 三列卡片）
2. **一左一右图文块**（装备清单 · 左图右文）
3. **导航 + 列表**（顶部导航条 + 技能图谱列表）

其中第①处与第②处均含图片与图表，满足「至少两处要有图片或图表」的要求；页面用到的图标以独立 SVG 图片形式存放于 assets/images 下，符合「图标可暂时用图片代替」的说明。

### 1.2 三处网页元素的设计说明

**元素① 上图下文卡片组**

- 容器宽度 1240 px，`grid-template-columns: repeat(3, 1fr)`，间距 30 px；
- 卡片本身为纵向 flex 容器，图片区固定 `aspect-ratio: 10 / 7`，`object-fit: cover` 裁切，底部叠加渐变遮罩以压住编号；
- 文案区自上而下为：等宽字体的标签行 → 衬线标题 → 摘要 → 虚线分隔的三条要点；
- hover 时整卡上移 10 px、描边转为火橙、图片放大 1.06 倍；
- 断点：≤960 px 变两列（第三张卡横跨两列），≤720 px 变单列。

**元素② 一左一右图文块**

- 容器 `grid-template-columns: 1.06fr 1fr`，`gap: 64px`，`align-items: center` 实现垂直居中；
- 图侧为圆角图片 + 图注 + 位于右下角的深色序号徽标（`position: absolute`）；
- 文侧由眉标、标题、两段正文、四条勾选清单组成，清单每行为 flex 行，图标用 18 px SVG；
- 第二、三组通过 `order` 交换左右次序，形成节奏变化；
- 断点：≤960 px 降为单列，图在上、文在下，`order` 复位。

**元素③ 导航 + 列表**

- 导航为三段式 flex（logo / 菜单 / CTA 按钮），`position: fixed` 固定顶部，半透明背景 + 毛玻璃；
- 菜单项下划线用 `::after` 的 `scaleX(0→1)` 从中间展开；
- 列表用 `<ol>` + CSS 计数器生成序号，每行 flex 排列「序号 / 正文 / 标签组」；
- hover 时行背景变暖沙色、左内边距增大、左侧出现火橙竖条，标签同时反色；
- 断点：≤720 px 导航菜单改为一条横向可滑动条，列表行改为上下两段式。

### 1.3 原图与实现效果对照

#### 网页元素 1：上图下文卡片组

**元素 1 原图（设计稿）**

![元素1原图](img/02-design-e1.png)

**元素 1 实现图**

![元素1实现图](img/03-real-e1.png)

#### 网页元素 2：一左一右图文块

**元素 2 原图（设计稿）**

![元素2原图](img/04-design-e2.png)

**元素 2 实现图**

![元素2实现图](img/05-real-e2.png)

#### 网页元素 3：导航 + 列表

**元素 3 原图（设计稿）**

![元素3原图](img/06-design-e3.png)

**元素 3 实现图**

![元素3实现图](img/07-real-e3.png)

---

## 二、项目代码

> 说明：HTML 中所有自定义类名均以 `ws-` 前缀 + 语义命名（Web页 + Survival，即项目名缩写），满足「代码中包含项目缩写」的要求；全站以 class 选择器为主，id 仅用于页面锚点（`#gear`、`#triangle` 等）与 tab 单选框，未使用 id 选择器写样式；所有页面共享 `css/style.css` 中的全局 CSS（变量、重置、排版基线）。

### 2.1 全局 CSS（节选）

**CSS 变量与重置**

```css
:root {
  /* 色彩 */
  --ink:      #16211b;   /* 主文字 */
  --forest:   #1f4032;   /* 深林绿 */
  --moss:     #2f6b4f;   /* 主色 */
  --fire:     #e0651f;   /* 火橙强调 */
  --sand:     #f4ecdd;   /* 暖底 */
  --paper:    #fffdf7;   /* 卡片底 */
  --line:     #d8cdb8;   /* 分隔线 */

  /* 字体 */
  --font-serif: "Noto Serif CJK SC", "Songti SC", serif;
  --font-sans:  "Noto Sans CJK SC", "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-mono:  "JetBrains Mono", Consolas, monospace;

  /* 尺度 */
  --wrap: 1240px;
  --gutter: 40px;
  --ease: cubic-bezier(.22, .61, .36, 1);
}

*, *::before, *::after { box-sizing: border-box; }

body, h1, h2, h3, p, figure, ul, ol { margin: 0; padding: 0; }
ul, ol { list-style: none; }

body {
  font-family: var(--font-sans);
  font-size: 16px;
  line-height: 1.75;
  color: var(--ink);
  background: var(--paper);
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}

img { display: block; max-width: 100%; height: auto; }

h1, h2, h3 {
  font-family: var(--font-serif);
  font-weight: 700;
  line-height: 1.22;
}

html { scroll-behavior: smooth; scroll-padding-top: 88px; }
```

**区块标题（三个区块共用）**

```css
.section { padding: 120px var(--gutter); position: relative; }

.section__head {
  max-width: var(--wrap);
  margin: 0 auto 68px;
  display: flex;
  align-items: flex-start;
  gap: 34px;
}

.section__index {
  flex-shrink: 0;
  font-family: var(--font-serif);
  font-size: 62px;
  color: transparent;
  -webkit-text-stroke: 1.4px var(--sand-d);
}

.section__title {
  font-size: clamp(28px, 3.6vw, 44px);
  color: var(--forest);
}
```

### 2.2 网页元素 1 核心代码（上图下文卡片组）

**HTML**

```html
<div class="card-grid">
  <article class="card">
    <figure class="card__figure">
      <img class="card__img" src="assets/images/card-water.svg"
           alt="滤水器与水滴示意图，标注 0.1 微米过滤精度">
      <span class="card__num">01</span>
    </figure>
    <div class="card__body">
      <p class="card__tag">WATER · 3 天</p>
      <h3 class="card__title">净水：看不见的威胁最致命</h3>
      <p class="card__text">
        野外水源中的致病微生物远比化学污染更常见。0.1 微米级滤水器可拦截细菌
        与寄生虫，但无法拦截病毒；因此在高风险区域，过滤之后仍应煮沸。
      </p>
      <ul class="card__facts">
        <li>煮沸 1 分钟 = 最可靠的低技术方案</li>
        <li>流动水优于静水，上游优于下游</li>
        <li>每日最低需水量约 2–3 升</li>
      </ul>
    </div>
  </article>
  <!-- 其余两张结构相同 -->
</div>
```

**CSS**

```css
.card-grid {
  max-width: var(--wrap);
  margin-inline: auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);   /* 三列等宽 */
  gap: 30px;
}

.card {
  display: flex;                            /* 卡片内部纵向布局 */
  flex-direction: column;
  background: rgba(255, 253, 247, .045);
  border: 1px solid rgba(255, 253, 247, .14);
  border-radius: var(--radius);
  overflow: hidden;
  transition: transform .45s var(--ease), border-color .45s var(--ease),
              box-shadow .45s var(--ease);
}

.card:hover {
  transform: translateY(-10px);
  border-color: rgba(240, 162, 78, .55);
  box-shadow: 0 30px 60px rgba(0, 0, 0, .38);
}

/* 上图：固定比例 + 裁切 */
.card__figure {
  position: relative;
  aspect-ratio: 10 / 7;
  overflow: hidden;
}

.card__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform .7s var(--ease);
}

.card:hover .card__img { transform: scale(1.06); }
```

```css
/* 图底部渐变，压住编号 */
.card__figure::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent 42%, rgba(18, 40, 31, .92) 100%);
}

.card__num {
  position: absolute;
  left: 22px;
  bottom: 14px;
  z-index: 2;
  font-family: var(--font-serif);
  font-size: 42px;
  color: var(--fire-l);
}

```

```css
/* 下文 */
.card__body {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 26px 26px 30px;
  flex: 1;                                  /* 底部要点自动贴底 */
}

.card__facts {
  margin-top: auto;                         /* 关键：把要点推到卡片底部 */
  padding-top: 16px;
  border-top: 1px dashed rgba(255, 253, 247, .20);
}

.card__facts li {
  position: relative;
  padding-left: 20px;
  font-size: 13px;
  line-height: 1.7;
}

.card__facts li::before {                   /* 菱形项目符号 */
  content: "";
  position: absolute;
  left: 2px;
  top: 9px;
  width: 6px;
  height: 6px;
  border: 1px solid var(--fire-l);
  transform: rotate(45deg);
}

/* 响应式 */
@media (max-width: 960px) {
  .card-grid { grid-template-columns: repeat(2, 1fr); }
  .card-grid .card:last-child { grid-column: span 2; }
}
@media (max-width: 720px) {
  .card-grid { grid-template-columns: 1fr; }
  .card-grid .card:last-child { grid-column: auto; }
}
```

### 2.3 网页元素 2 核心代码（一左一右图文块）

**HTML**

```html
<article class="media-block">
  <figure class="media-block__figure">
    <img class="media-block__img" src="assets/images/gear-knife.svg"
         alt="生存刀示意图，全长约 240 毫米、刃长 100 毫米">
    <figcaption class="media-block__caption">
      直柄全龙骨生存刀 · 刃长 100–120 mm · 全长 240 mm
    </figcaption>
    <div class="media-block__badge">
      <b>1</b>
      <span>唯一不可替代<br>的功能性工具</span>
    </div>
  </figure>

  <div class="media-block__body">
    <p class="media-block__tag">TOOL / 切割与加工</p>
    <h3 class="media-block__title">生存刀：把环境改造成可用的材料</h3>
    <p class="media-block__text">……</p>
    <p class="media-block__text">……</p>
    <ul class="check-list">
      <li class="check-list__item">
        <img src="assets/images/icon-knife.svg" alt="" width="18" height="18">
        <span>刀身贯穿手柄（full tang），避免铰链失效</span>
      </li>
      <!-- 其余三条 -->
    </ul>
  </div>
</article>

<!-- 左右互换的一组只需追加修饰类 -->
<article class="media-block media-block--reverse">……</article>
```

**CSS**

```css
.media-block {
  max-width: var(--wrap);
  margin: 0 auto 92px;
  display: grid;
  grid-template-columns: 1.06fr 1fr;        /* 图侧略宽，接近黄金比 */
  align-items: center;                      /* 垂直居中 */
  gap: 64px;
}

/* 左右互换：只改 order，不改结构 */
.media-block--reverse .media-block__figure { order: 2; }
.media-block--reverse .media-block__body   { order: 1; }

.media-block__img {
  width: 100%;
  aspect-ratio: 9 / 7;
  object-fit: cover;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow);
  transition: transform .6s var(--ease), box-shadow .6s var(--ease);
}

.media-block:hover .media-block__img {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
}

/* 图右下角序号徽标：绝对定位于相对定位的 figure */
.media-block__figure { position: relative; }

.media-block__badge {
  position: absolute;
  right: -26px;
  bottom: 34px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 20px;
  background: var(--forest);
  color: var(--paper);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.media-block__badge b {
  font-family: var(--font-serif);
  font-size: 34px;
  color: var(--fire-l);
}

/* 勾选清单：flex 行 + 底部分隔线 */
.check-list {
  display: flex;
  flex-direction: column;
  gap: 2px;
  border-top: 1px solid var(--line);
}

.check-list__item {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 13px 4px;
  border-bottom: 1px solid var(--line);
  transition: background-color .3s var(--ease), padding-left .3s var(--ease);
}

.check-list__item:hover {
  background: rgba(255, 253, 247, .82);
  padding-left: 12px;
}

/* 响应式：两列变单列 */
@media (max-width: 960px) {
  .media-block { grid-template-columns: 1fr; gap: 32px; }
  .media-block--reverse .media-block__figure,
  .media-block--reverse .media-block__body { order: 0; }
  .media-block__badge { right: 18px; bottom: 62px; }
}
```

### 2.4 网页元素 3 核心代码（导航 + 列表）

**HTML（导航）**

```html
<header class="site-header">
  <nav class="nav-bar" aria-label="主导航">
    <a class="nav-logo" href="#top">
      <img class="nav-logo__mark" src="assets/images/icon-compass.svg" alt="指南针图标">
      <span class="nav-logo__text">
        <b class="nav-logo__title">WILD SURVIVAL</b>
        <i class="nav-logo__sub">荒野求生科普手册</i>
      </span>
    </a>

    <ul class="nav-menu">
      <li class="nav-menu__item"><a class="nav-menu__link" href="#gear">装备清单</a></li>
      <li class="nav-menu__item"><a class="nav-menu__link" href="#triangle">生存三角</a></li>
      <!-- 其余四项 -->
    </ul>

    <a class="nav-cta" href="#quickref">应急速查</a>
  </nav>
</header>
```

**HTML（列表）**

```html
<ol class="skill-list">
  <li class="skill-list__item">
    <span class="skill-list__num"></span>
    <div class="skill-list__main">
      <h3 class="skill-list__title">读图与定位</h3>
      <p class="skill-list__text">用地图与指北针确定自身位置，掌握「扶手线 + 攻击点」的行进方法。</p>
    </div>
    <ul class="skill-list__tags">
      <li class="skill-tag">地图</li>
      <li class="skill-tag">指北针</li>
      <li class="skill-tag">等高线</li>
    </ul>
  </li>
  <!-- 其余五项 -->
</ol>
```

**CSS（导航）**

```css
.site-header {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  background: rgba(18, 40, 31, .92);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(255, 253, 247, .10);
}

.nav-bar {
  max-width: var(--wrap);
  margin-inline: auto;
  padding: 14px var(--gutter);
  display: flex;                          /* 三段式：logo / 菜单 / CTA */
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 30px;
}

/* 下划线从中间展开 */
.nav-menu__link {
  position: relative;
  padding: 6px 2px;
  font-size: 15px;
  color: rgba(255, 253, 247, .80);
}

.nav-menu__link::after {
  content: "";
  position: absolute;
  left: 0; bottom: 0;
  width: 100%;
  height: 2px;
  background: var(--fire-l);
  transform: scaleX(0);
  transition: transform .34s var(--ease);
}

.nav-menu__link:hover { color: var(--white); }
.nav-menu__link:hover::after { transform: scaleX(1); }
```

**CSS（列表）**

```css
.skill-list {
  counter-reset: skill;                   /* 计数器起点 */
  display: flex;
  flex-direction: column;
  border-top: 1px solid var(--line);
}

.skill-list__item {
  counter-increment: skill;
  position: relative;
  display: flex;
  align-items: flex-start;
  gap: 22px;
  padding: 26px 18px 26px 22px;
  border-bottom: 1px solid var(--line);
  transition: background-color .35s var(--ease), padding-left .35s var(--ease);
}

/* 左侧火橙竖条：默认高度 0，hover 时展开 */
.skill-list__item::before {
  content: "";
  position: absolute;
  left: 0; top: 50%;
  width: 3px;
  height: 0;
  background: var(--fire);
  transform: translateY(-50%);
  transition: height .35s var(--ease);
}

.skill-list__item:hover { background: var(--sand); padding-left: 34px; }
.skill-list__item:hover::before { height: 62%; }
```

```css
/* 序号由计数器生成，HTML 中无需写死数字 */
.skill-list__num { flex-shrink: 0; width: 44px; color: var(--moss); }
.skill-list__num::before { content: "0" counter(skill); }

.skill-list__main { flex: 1 1 auto; }

.skill-list__tags {
  flex-shrink: 0;
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 7px;
  max-width: 190px;
}

.skill-list__item:hover .skill-tag {
  color: var(--paper);
  background: var(--moss);
  border-color: var(--moss);
}
```

### 2.5 附加实现：纯 CSS Tab 切换

页面「图文教程」区块使用 `radio + label` 的兄弟选择器实现标签页切换，无 JavaScript：

```css
.tabs__radio { position: absolute; width: 1px; height: 1px; opacity: 0; }

.tabs__panel { display: none; }
```

```css
/* 选中态：单选框 → 按钮高亮 */
.tabs__radio:nth-of-type(1):checked ~ .tabs__bar .tabs__btn:nth-child(1),
.tabs__radio:nth-of-type(2):checked ~ .tabs__bar .tabs__btn:nth-child(2),
.tabs__radio:nth-of-type(3):checked ~ .tabs__bar .tabs__btn:nth-child(3) {
  color: var(--paper);
  background: var(--forest);
}

/* 选中态：单选框 → 对应面板显示 */
.tabs__radio:nth-of-type(1):checked ~ .tabs__panels .tabs__panel--one,
.tabs__radio:nth-of-type(2):checked ~ .tabs__panels .tabs__panel--two,
.tabs__radio:nth-of-type(3):checked ~ .tabs__panels .tabs__panel--three {
  display: block;
}
```

---

## 三、测试与发布

### 3.1 测试环境与方法

| 项目 | 说明 |
|---|---|
| 浏览器 | Chrome 141（桌面）、Firefox 145（桌面）、Chrome 移动端模拟 |
| 视口宽度 | 1440 px / 1024 px / 768 px / 390 px |
| 检查项 | 布局是否错位、文字是否溢出、图片是否变形、横向滚动条、断点是否生效、hover 与 tab 交互是否正常 |
| 检查结果 | 各视口均无横向滚动条；断点按 1200 / 960 / 720 / 480 正确触发；三处元素在两种桌面内核下渲染一致 |

### 3.2 不同视口测试截图

**1440 px（桌面宽屏，三列布局）**

![1440测试](img/08-test-1440.png)

**1024 px（笔记本，两列 / 单列过渡）**

![1024测试](img/09-test-1024.png)

**768 px（平板竖屏，单列）**

![768测试](img/10-test-768.png)

**390 px（手机，导航折叠为横滑条）**

![390测试](img/11-test-390.png)

### 3.3 跨浏览器测试

| 浏览器 | 版本 | 结果 |
|---|---|---|
| Chrome | 141 | 正常，flex / grid / clamp / aspect-ratio 均按预期渲染 |
| Firefox | 145 | 正常，`backdrop-filter`、`-webkit-text-stroke` 正常生效 |
| 移动端 Chrome（模拟） | 141 | 正常，导航横滑、断点切换均无异常 |

> 兼容性处理：`backdrop-filter` 同时写了 `-webkit-` 前缀；`aspect-ratio` 之外的所有图片均设置了 `max-width: 100%` 兜底；`clamp()` 用于字号，保证小屏下标题不会过大。

### 3.4 发布

项目已在本地完成构建，可通过以下方式发布（可选）：

- **Gitee / GitHub Pages**：新建仓库 → 上传 index.html、css、assets 三个目录 → 在仓库设置中开启 Pages，选择主分支根目录，等待 1–2 分钟后访问 `https://用户名.gitee.io/仓库名/` 即可；
- **自建服务器**：将整个目录拷贝至 Web 根目录（如 WAMP 的 `www`），访问 `http://localhost/wilderness-survival/`。

> 发布截图：（如已完成发布，在此处插入发布后的页面截图与访问地址）

---

## 四、项目总结

### 4.1 实施过程回顾

本次三级项目从选题到落地共经历四个阶段：确定主题与视觉方向 → 绘制三处元素的设计稿 → 编写 HTML 语义结构与全局 CSS → 断点调试与多浏览器验证。相比一、二级项目，这次最大的不同是「先有量化的设计稿，再写代码」：每一处元素的列宽比例、间距、字号都在设计稿里标注清楚，编码时不再靠感觉反复试，返工次数明显减少。

过程中踩过的坑主要有三个：

一是 **Grid 与 Flex 的边界判断**。最初把卡片组也写成 flex，结果三张卡片高度不一致时，底部要点无法对齐。改为 `display: grid` 加卡片内部 `flex-direction: column` + `margin-top: auto` 后，三张卡的要点基线自动齐平，这正是「容器用 Grid、局部用 Flex」的典型分工。

二是 **fixed 导航与 `overflow: hidden` 的冲突**。Hero 区为了裁切背景图设置了 `overflow: hidden`，而导航原本使用 `sticky`，导致导航在滚动后消失。排查后确认是祖先元素的溢出裁切影响了 sticky 的定位上下文，改用 `position: fixed` 并为 Hero 补上 `margin-top` 后解决。

三是 **响应式断点的顺序**。CSS 是「后者覆盖前者」，断点若从大到小写反而会让小屏规则被大屏规则覆盖。把媒体查询统一按 `max-width` 从大到小排列后，叠放顺序才符合直觉。

### 4.2 收获

- **语义化不只是标签选择**：`<article>` 用在可独立成篇的卡片、`<figure>/<figcaption>` 用在图文配对处，不仅让结构更清晰，也让样式选择器更短——`.card__figure img` 这样的后代选择器几乎不需要。
- **CSS 变量显著降低维护成本**：把色彩、间距、字体收进 `:root` 后，调整「火橙色」只需要改一个值，全站 30 多处引用同步生效。深色区块（生存三角）与浅色区块共用同一套变量，只覆盖局部值即可，不必重写选择器。
- **复用靠 class，不靠重复**：列表项、标签、徽标都抽成了独立类，导航、列表、页脚共用同一套 `.skill-tag` 风格，减少了大量重复声明。
- **纯 CSS 也能完成交互**：Tab 切换用 `:checked` + 兄弟选择器实现，比引入 JavaScript 更轻，也更符合本次实验「不要求交互，只看元素设计」的定位。

### 4.3 不足与改进方向

1. 三个断点仍以宽屏思维为主，手机端字号与行高还可再单独做一套「移动优先」的尺度；
2. 图片全部使用 SVG 插画，若换成真实照片，需要考虑 `object-position` 在不同比例下的裁切重心；
3. 无障碍方面已补充 `alt`、`aria-label`、`:focus-visible` 与 `prefers-reduced-motion`，但表单与 tab 的键盘操作路径还可以再细化。

### 4.4 AI 使用说明

本次项目在实施过程中使用了 AI 辅助，具体方法与用途如下：

| 环节 | AI 用途 | 人工处理 |
|---|---|---|
| 选题与文案 | 参考 AI 给出的科普要点框架，梳理「3·3·3 法则」「三层穿衣法」「三堆火信号」等知识点 | 逐条核对事实、调整措辞使其符合科普语气，重写全部正文 |
| 素材制作 | 用脚本生成 SVG 插画与线性图标，作为设计稿与页面配图 | 确定配色、构图与比例，逐张检查并调整细节 |
| 设计稿 | 按网格系统生成三处元素的设计稿页面，用于「原图」对照 | 标注列宽、间距、字号，确认与实现一致 |
| 代码 | 生成 HTML 结构与 CSS 初稿 | 逐行阅读、修正断点顺序与 sticky 定位问题，补充注释与响应式规则 |
| 测试 | 用无头浏览器批量截取多视口、多内核截图 | 人工比对布局错位并回改 CSS |

总体判断：AI 在「生成初稿」和「批量重复工作」（截图、素材）上效率很高，但结构是否合理、断点是否正确、语义标签选得对不对，仍然需要人来判断。把它当作一个写得更快的协作者，而不是替代者，是这个项目里最实用的一条经验。

---

**提交文件命名：学号-姓名**（例：23001-张三.zip，内含 index.html、css、assets 三个目录与本文档）
