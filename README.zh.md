# needs-to-design

[English](README.md)

把**两个人各自的需求**变成**一个两人都能接受的设计**的方法。它来自 Two Worlds Bridge 研究（哈佛 MDE 论文，2026），在研究里用来让 AI 替两个人设计一座桥；这里去掉了桥，换成了通用的写法。

## 里面有什么

| 文件 | 用途 |
|---|---|
| [`METHOD.md`](METHOD.md) | 方法本身：十步、每一步为什么存在、已知的局限。给人读的。 |
| [`skills/two-person-design/SKILL.md`](skills/two-person-design/SKILL.md) | Claude Code skill：在任何项目里输入 `/two-person-design` 就按这十步走。 |
| [`examples/shared-balcony.md`](examples/shared-balcony.md) | 一个编出来的完整例子：两个室友共用一个阳台。 |

## 十步一览

1. 需求墙：一条需求一张卡，保留原话
2. 参与者和关系：谁和谁会相遇，会出什么事，推出一件事
3. Kano 分级：每人最多两条"必须有"
4. 两个人各一句工作故事
5. 一个 How might we 问题装下两人
6. 时刻检查：日常、晚上、它动起来的时候……
7. 整体描述：一两句话，冲突先在时间或空间上分开
8. 逐条决定：必须项先来，用说话人自己的词命名新部件
9. 诚实的形状：没人要过的，一样不加
10. 出图：只读这一份说法

## 在别的项目里用

**方式一：作为插件安装（任何电脑、任何项目）**

在 Claude Code 里依次输入：

```
/plugin marketplace add VividaDiva/needs-to-design
/plugin install needs-to-design@needs-to-design
```

之后输入 `/needs-to-design:two-person-design`，再贴上两个人说的话。更新方法后，用 `/plugin marketplace update needs-to-design` 拉取新版本。

**方式二：本机所有项目直接用**

```bash
git clone https://github.com/VividaDiva/needs-to-design.git ~/Documents/GitHub/needs-to-design
mkdir -p ~/.claude/skills && ln -s ~/Documents/GitHub/needs-to-design/skills/two-person-design ~/.claude/skills/two-person-design
```

之后输入 `/two-person-design`。改了仓库里的 SKILL.md 就立刻生效。

**方式三：只给某个项目用**

把 `skills/two-person-design/` 复制到那个项目的 `.claude/skills/` 下，随项目一起提交。

## 隐私

这个仓库**不包含**任何研究参与者的数据：没有原话、名字和图片。例子都是编的。研究数据另存，不进这个仓库。

## 出处

研究系统里对应的实现：`two-worlds-bridge` 仓库（私有），标签 `toolkit-2026-11`，文件 `agents/usertest/builder.mjs`。

## 许可证

[MIT](LICENSE)
