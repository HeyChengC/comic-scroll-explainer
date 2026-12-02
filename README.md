<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.png">
  <img alt="comic-scroll-explainer" src="docs/assets/banner-light.png" width="100%">
</picture>

<br>

<h1>comic-scroll-explainer 竖屏长漫画解说</h1>

<p>一份口播稿进去，出来一条竖屏漫画片。整条片是一张往下翻的长漫画，镜头停一下，甩到下一格，再停。每句话都有个小角色当场演出来。</p>

<p>
  <img src="https://img.shields.io/badge/aspect-9%3A16%20Scroll-1D4ED8?style=flat-square" alt="9:16 Scroll">
  <img src="https://img.shields.io/badge/engine-SVG%20seek(t)%20%2B%20tokens.json-16181D?style=flat-square" alt="SVG Engine">
  <img src="https://img.shields.io/badge/agents-Claude%20Code%20%C2%B7%20Codex-4B505C?style=flat-square" alt="Agents">
</p>

<p>
  <a href="#30-秒-demo">30 秒 Demo</a> ·
  <a href="#它和口播配插图有什么不一样">和口播配插图有什么不一样</a> ·
  <a href="#怎么用">怎么用</a> ·
  <a href="#里面有什么">里面有什么</a> ·
  <a href="#现在的状态与说明">状态与说明</a>
</p>

</div>

---

## 30 秒 Demo

这是用这个 skill 做的 30 秒 demo，讲「做视频的意义，或许就是证明你费了劲」。

![开头：片名格，一个蓝瓶盖砸到园丁鸟脚边](docs/01-hook.gif)

上面是开头 7 秒：片名一上来就在，一个蓝瓶盖「啪」地落到园丁鸟脚边。然后镜头往下甩，甩出澳大利亚地图、园丁鸟的名字标签，再甩到它和雌鸟，头上冒出一座小房子的念头。

![蓝色的花、蓝色的浆果、蓝瓶盖，一格一格弹出来](docs/02-blue.gif)

8–15 秒。草茎小房子搭好了，旁白每念一样蓝色的东西，上面就弹出一个小格：蓝花、蓝浆果、蓝瓶盖和吸管。然后鸟把它们一件一件叼回门口。

![去隔壁偷瓶盖、拆房子，日历一页页翻](docs/03-steal.gif)

19.5–27.5 秒。房子只给雌鸟看。有的雄鸟去隔壁偷蓝瓶盖，顺手把人家房子拆了，拆的那一帧蹦出一个拟声字。接着「力气是装不出来的」，日历一页页翻，「你花了多少天」。

这条 demo 是一个没看过参考片的新 agent，只读这个 skill 做出来的。文案和配音是现成的，画面、分镜、动作、配乐都是它定的。

---

## 它和「口播配插图」有什么不一样

让 AI 做漫画解说，它通常一句话配一张图，图上慢推、淡入淡出。看几秒就腻。

这个 skill 只认一条：

> 漫画往下翻的顺序就是论证的顺序。论证走一步，镜头甩到下一格。

所以：

- 角色固定几个：主角（你/我）、一个蓝色的 AI、一只比喻动物。每句话是他们做的一个动作，不是一张静图。
- 抽象的道理换成人人认得的东西：讲「费劲」就是园丁鸟一根根搭草茎。
- 名字贴白底黑框标签，证据露出真排版的原件，动作做完那一帧出拟声字。
- 插画用 AI 生成（统一画风的透明素材），格子、字、镜头、特效全用代码画，每一帧可以单独渲出来检查。

---

## 怎么用

装进 `~/.claude/skills/`（也可以直接把仓库链接发给 Claude Code / Codex 让它装）：

```bash
git clone https://github.com/HeyChengC/comic-scroll-explainer.git ~/.claude/skills/comic-scroll-explainer
```

装完重启 Agent，说「做一条竖屏漫画解说」或者「用漫画讲一个观点」。它会按这个顺序走，每一站都有产物：

```text
文案 → 蓝图和逐句导演表 → 生图素材 → 搭工程 → 720p 预览自查 → 1080p 成片
```

要的东西：**Node.js**、**Python**、**ffmpeg**、一个能出图的生图接口。

---

## 里面有什么

| 文件 | 干什么 |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | 入口：流程、每站产物 |
| [`style-card.md`](style-card.md) | 风格判断 17 节，每条带参考片的时间点 |
| [`tokens.json`](tokens.json) | 量出来的数：甩镜时长、格子几何、字幕、弹入、色板 |
| [`references/`](references/) | 生图方法、配乐音效、样片前自查表 |
| [`engine/`](engine/) | SVG 渲染引擎，按时间逐帧渲染（用法见 [`engine/ENGINE.md`](engine/ENGINE.md)） |
| [`scripts/`](scripts/) | 生主角姿势、批量生图、抠图、字幕对齐 |
| [`examples/demo30-bowerbird/`](examples/demo30-bowerbird/) | 园丁鸟 30 秒完整 demo：蓝图、`film.js`、提示词和复盘 |

---

## 现在的状态与说明

- 30 秒 demo 做完了，完整的 130.8 秒成片还没出。
- 风格学自两条 AI 时代人文观点类参考片，`style-card.md` 里的参考时间点仅用于分析风格和学习研究，版权归原作者所有；如有问题请在 [Issues](https://github.com/HeyChengC/comic-scroll-explainer/issues) 联系。
- 微信：`Yangdavee`（备注来意） · GitHub：[@HeyChengC](https://github.com/HeyChengC)
