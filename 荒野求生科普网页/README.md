# 荒野求生科普网页 · 三级项目

《高级网页设计Ⅰ》网页元素设计 课程实验项目

---

## 目录结构

```
wilderness-survival/
├─ index.html                    主页面（HTML5 语义化结构）
├─ css/
│  └─ style.css                  全站样式（变量 / 重置 / 组件 / 响应式，约 1200 行）
├─ assets/
│  └─ images/                    13 个 SVG 素材（插画 + 线性图标）
│     ├─ hero-wild.svg           首屏山脊松林场景
│     ├─ gear-knife.svg          生存刀
│     ├─ gear-fire.svg           石圈火塘
│     ├─ gear-shelter.svg        单坡庇护所
│     ├─ card-water/warm/signal.svg   上图下文卡片配图
│     ├─ list-mountain.svg       技能列表配图
│     └─ icon-*.svg              12 个 24×24 线性图标
├─ design/
│  ├─ mockup.html                三处元素的设计稿（浏览器打开可重新截图）
│  ├─ design-element1~3.png      设计稿截图（报告中的「原图」）
│  └─ real-element1~3.png        实现效果截图（报告中的「实现图」）
├─ test/                         多视口 / 多内核测试截图
│  ├─ chromium-w1440/1024/768/390.png
│  └─ firefox-w1440.png
└─ report/
   ├─ 学号-姓名 项目报告.docx       ★ 提交用的项目报告
   ├─ report.md / report.html     报告源文件
   └─ img/                        报告内嵌图片
```

## 打开方式

直接用浏览器打开 `index.html` 即可（无需构建、无需服务器）。

## 三处网页元素

| # | 元素 | 位置 | 布局 |
|---|---|---|---|
| ① | 上图下文卡片组 | 「生存三角」区块 | Grid 三列 + 卡片内 Flex |
| ② | 一左一右图文块 | 「装备清单」区块 | Grid `1.06fr 1fr` |
| ③ | 导航 + 列表 | 顶部固定导航 /「技能图谱」区块 | Flex 三段式 + CSS 计数器 |

## 技术要点

- **布局**：全站 Flexbox + Grid，未使用 `float`，未使用 `<table>` 做布局；
- **选择器**：以 class 为主，遵循 BEM 命名（`.card__title`、`.media-block--reverse`），id 仅用于锚点与 tab 状态；
- **全局 CSS**：`:root` 变量统一管理色彩 / 字体 / 尺度，重置 + 排版基线在文件头部集中定义；
- **响应式**：1200 / 960 / 720 / 480 四档断点，媒体查询按 `max-width` 从大到小排列；
- **交互**：hover 过渡、导航下划线展开、纯 CSS Tab（`:checked` + 兄弟选择器），零 JavaScript；
- **可访问性**：`alt`、`aria-label`、`:focus-visible`、`prefers-reduced-motion`；
- **素材**：全部为手写 SVG，可无损缩放，无外部依赖，离线可用。

## 报告填写提示

`report/学号-姓名 项目报告.docx` 中需要你补充的地方：

1. 首页「学号 / 姓名 / 班级」三条下划线；
2. 3.4 节发布截图（如果已发布到 Gitee / GitHub / 自建服务器）；
3. 提交前把文件名改为 `学号-姓名.docx`，与源码压缩包 `学号-姓名.zip` 一起提交。

## 浏览器验证

| 浏览器 | 结果 |
|---|---|
| Chrome 141 | 通过 |
| Firefox 145 | 通过 |
| Chrome 移动端（390×844） | 通过，页面无横向滚动条 |
