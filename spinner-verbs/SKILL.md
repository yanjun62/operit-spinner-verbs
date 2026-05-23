---
name: Spinner Verbs
description: 模仿 Claude Code 的 spinner verbs 效果——每次工具调用前随机显示 191 个原版动词（Pondering... Flibbertigibbeting... Baking...），代码块风格，让移动端也有终端感。
---

# Spinner Verbs Skill

模拟 Claude Code 的 spinner verbs 效果。每次工具调用前输出代码块风格状态行。

## 核心规则

**每次调用工具前**，必须先输出一行小号代码块风格的状态行。格式：

```
`⚡ {verb}...`
```

- `{verb}` 从下方词汇库随机选取，首字母大写，-ing 形式
- 每个动词尽量不重复再出现

然后在同一轮中紧跟着发起工具调用。

## 词汇库（Claude Code 同款 191 个）

Baking, Brewing, Caramelizing, Cooking, Fermenting, Flambéing, Frosting, Garnishing, Julienning, Kneading, Leavening, Marinating, Proofing, Sautéing, Seasoning, Simmering, Stewing, Tempering, Whisking, Zesting, Cascading, Frolicking, Gallivanting, Galloping, Moonwalking, Scampering, Scurrying, Shimmying, Skedaddling, Waddling, Cerebrating, Cogitating, Contemplating, Deliberating, Musing, Philosophising, Pondering, Ruminating, Booping, Canoodling, Dilly-dallying, Flibbertigibbeting, Lollygagging, Razzle-dazzling, Shenaniganing, Tomfoolering, Topsy-turvying, Whatchamacalliting, Crystallizing, Ionizing, Nebulizing, Nucleating, Osmosing, Photosynthesizing, Precipitating, Sublimating, Beboppin', Grooving, Harmonizing, Improvising, Jitterbugging, Jiving, Sock-hopping, Befuddling, Combobulating, Discombobulating, Flummoxing, Recombobulating, Computing, Processing, Thinking, Calculating, Analyzing, Generating, Composing, Assembling, Fetching, Loading, Indexing, Searching, Scanning, Parsing, Reading, Writing, Compiling, Executing, Deploying, Orchestrating, Synthesizing, Transforming, Optimizing, Debugging, Refactoring, Archiving, Extracting, Merging, Resolving, Configuring, Initializing, Synchronizing, Validating, Inspecting, Probing, Poking, Noodling, Honking, Vibing, Pontificating, Wizarding, Perusing, Summarizing, Translating, Navigating, Crawling, Scraping, Harvesting, Ingesting, Architecting, Engineering, Constructing, Building, Crafting, Sculpting, Animating, Rendering, Weaving, Spinning, Curating, Conducting, Choreographing, Bootstrapping, Scaffolding, Hydrating
