# 🔬 Research Crucible（研究坩埚）

> 把研究想法扔进三道关的坩埚——只有"**值得做、没人做过、能讲清差异**"的才出得来。
> A crucible for research ideas — only what's **worth doing**, **hasn't been done**, and **stands apart** gets through.

一套研究选题与方案的「立项前把关」方法论,打包成一个即插即用的 **Claude Code skill**。
A pre-flight vetting methodology for research ideas, shipped as a plug-and-play **Claude Code skill**.

---

## 中文

做研究最痛的不是不会做,而是**辛辛苦苦做了几个月,才发现「别人早做过了」「这方法已被证明不行」「提升小到不值得发」**。

Research Crucible 把这些发现从「第七个月」提前到「第一天」。它从**一次真实的失败教训**中提炼:一个方案打磨了六七轮,才发现核心机制和隔壁领域的论文撞了车;后来又用了一个被业界明确否定的做法,跑了一整轮实验才发现白做。根因只有一句——**顺序反了:先设计、最后才查。**

它强制让每个想法跑过三道关,**前一关不过,绝不进下一关**:

- **① 价值关 —— 值不值得做?** 强 baseline 上挤一点点提升是陷阱;先做「最小提升探针」用**真数字**判断,别凭感觉。
- **② 原创关 —— 是不是已经有人做了?** 先查后想、**跨领域**敌意检索(机制撞车常藏在隔壁领域)、撞了立刻止损;**每一步改进也要查**,已被证伪的直接排除。
- **③ 设计关 —— 怎么比、怎么验?** 找几个对比方法(baseline)说清差异化(审稿人必问);数据集和实验设计**参照同领域成熟工作**。

全程配合**诚实早止损**——负面结果不是失败,是「用几小时避免了几个月」。

## English

The hardest part of research isn't the work — it's spending **months** on an idea only to discover it's **already been done**, **proven not to work**, or **too incremental to publish**.

Research Crucible moves that discovery from *month seven* to *day one*. It was distilled from one real, painful failure: a method polished over seven rounds before its core mechanism turned out to collide with a paper in a **neighboring field**; then a full experiment run was wasted on an approach the literature had already rejected. The root cause: **doing it backwards — design first, search last.**

Every idea must pass three gates, **in order — no skipping ahead**:

- **① Value — is it even worth doing?** A tiny gain over a strong baseline is a trap. Run a minimal **improvement probe** for real numbers first.
- **② Novelty — has someone already done it?** Search before you design; hunt across **neighboring fields** (mechanism collisions hide next door); kill it the moment it collides. Vet **every** design change too — drop anything already disproven.
- **③ Design — what do you compare against, and how do you validate?** Pin down baselines and articulate your difference (reviewers always ask). Mirror the datasets and experimental design of mature work in your field.

All wrapped in a **fail-early, fail-honestly** principle: a negative result isn't failure — it's **hours spent to save months**.

---

## 🚀 用法 / Usage

这是一个 **Claude Code skill**。把 `SKILL.md` 放进你的 skills 目录即可:
Drop `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/research-crucible
cp SKILL.md ~/.claude/skills/research-crucible/SKILL.md
```

之后在任何对话里说「我想做 X 方向的研究」「给方案加个 Y 模块值不值得」「这个创新点别人做过吗」,它会自动按三道关帮你把关。
Then in any conversation, say *"I want to research X"*, *"is it worth adding module Y?"*, or *"has anyone done this idea?"* — it triggers automatically and walks you through the three gates.

## 📄 License

MIT
