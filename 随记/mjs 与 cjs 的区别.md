---
tags: [JavaScript, Node]
created: 2026-10-19
---

# mjs 与 cjs 的区别

## 一句话结论
后缀是写给 Node 看的标签：`.mjs` 强制按官方新标准 ESM（用 import/export）解读，`.cjs` 强制按老规矩 CommonJS（用 require）解读。

## 先分清两个词：模块、模块系统
- **模块（module）**：指文件本身。一个 .mjs / .cjs / .js 文件就是一个模块——"一个文件一个模块"这个说法是对的。
- **模块系统（module system）**：指"文件之间怎么借代码"的那套约定。ESM 和 CommonJS 是两套不同的模块系统。
- 补充：npm 装的第三方包整体也算"一个模块"，严格说模块不一定只有一个文件；日常按"一个文件 = 一个模块"理解够用。

## 问题背景
项目里同时出现 .mjs、.cjs、.js 三种后缀，分不清各自是什么、为什么要有前两种；连带追问：为什么需要两套规矩。

## 解释
（写给三个月后的自己）

### 后缀决定规矩

| 后缀 | Node 按哪套规矩处理 |
|---|---|
| `.cjs` | 强制 CommonJS |
| `.mjs` | 强制 ESM |
| `.js` | 看项目的 package.json：没写 `"type"` 或写 `"commonjs"` → CommonJS；写 `"type": "module"` → ESM |

两种写法对照：

```js
// old.cjs —— CommonJS
const { add } = require('./math.cjs');  // 引入
module.exports = { add };               // 导出
```

```js
// new.mjs —— ESM
import { add } from './math.mjs';       // 引入
export { add };                         // 导出
```

`.mjs` / `.cjs` 的意义：**后缀强制指定规矩，不看 package.json 脸色**。两种规矩混用的项目（老代码 CommonJS、新代码 ESM），或想把文件类型标得一目了然时，用这两个后缀。

### 为什么会有两套规矩

不是"需要"两套，是"甩不掉"一套——历史遗留：

1. 2009 年 Node 诞生时，JavaScript 官方还没有"文件之间借代码"的标准，Node 等不及自己发明了 CommonJS（require）救急；
2. 2015 年官方才定出 ESM（import/export），浏览器和 Node 都认；
3. 此时全世界已有海量 CommonJS 项目和 npm 老包（很多至今没人维护），废弃不现实，Node 只能两套都养着。

两套不只是写法不同，干活方式也不同：import 必须写在文件顶层、要借什么提前声明，打包工具开工前就能看清整个项目的依赖全貌——构建更快，还能自动删掉没被用到的代码（tree-shaking，摇树优化）；require 是运行到那一刻才当场去读文件，工具无法提前分析。所以新标准确实更优。

类比：老房子旧插座（CommonJS）和新国标插座（ESM）长期并存，后缀和 type 开关就是"双规格插座面板"。代码世界比插座宽容的地方：ESM 通常能直接借用 CommonJS 老包（Node 自动转换）。

## 易混淆 / 关键点
- 后缀和写法必须配套：`.mjs` 里用 `require` 会报错，`.cjs` 里用 `import` 也会报错。
- 经典报错 `Cannot use import statement outside a module`：Node 把文件当成 CommonJS 了。解法：后缀改成 `.mjs`，或在 package.json 里加 `"type": "module"`。
- 这套后缀规则只对 Node 有意义；浏览器不看后缀，看 `<script type="module">`。
- 新项目建议统一 ESM（`"type": "module"` + 普通 .js），只在兼容老代码时才碰 CommonJS。

## 延伸
- 判断陌生项目用哪套规矩：先看 package.json 的 `"type"` 字段，再看具体文件的后缀。
- Node 是什么、package.json 完整说明见 [[Node.js 是什么]]
