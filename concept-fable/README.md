# concept-fable-skill

一个跨工具 skill：**你给它一个具体的概念 / 问题，它用一个机制同构的寓言讲出来**。灵感来自 Amanda Askell 在访谈中分享的学习法。

## 用法

给 skill 一个具体的输入，它会帮你写寓言 + 配一段清晰解释。

```
/concept-fable 黄金ETF和黄金现货的区别
/concept-fable 什么是傅里叶变换
/concept-fable CAP 定理
/concept-fable 为什么会有通货膨胀
/concept-fable 乐观锁和悲观锁的区别
```

或者自然语言触发：

```
用寓言解释一下公钥加密是怎么工作的
用故事讲清楚货币和信用的关系
Askell 寓言法讲讲 Rust 的所有权
```

## 输入类型

不同类型的输入，skill 会组织不同结构的故事：

| 输入形态 | 例子 | 故事结构 |
|---------|------|----------|
| 单一概念 | "什么是傅里叶变换" | 一个主角 + 一段经历 |
| 对比 / 差异 | "黄金ETF 和黄金现货的区别" | 两个并置角色 / 两条平行线 |
| 关系 | "货币和信用的关系" | 系统里要素互动 |
| 机制 | "公钥加密怎么工作" | 过程逐步展开 |
| 因果 | "为什么会有通货膨胀" | 前因 → 反馈 → 后果 |
| 常见误解 | "大家以为 X 是 Y 其实不是" | 先走错路再发现真相 |

## 输出结构

每次固定两段：

1. **寓言**（中文 400-800 字）：用具体角色和情境把概念的因果骨架"演"出来。里面不会出现概念的专业术语。你读到结尾时会隐约意识到"这好像在讲某个更大的东西"。
2. **"——其实讲的是"**（150-300 字）：点出概念名，解释核心机制，把寓言里的具体元素 → 概念组件明确对应起来。

为什么这样比直接讲定义管用：读者是**自己从故事结构里拼出概念的形状**，这种主动建构比被动接受记得牢得多。

## 核心设计

这个 skill 有三个强约束，让它不会退化成"打比方"：

1. **同构 > 类比**。故事的因果结构必须真的映射概念的因果结构，而不是表面相似。
2. **不剧透**。寓言里不出现概念术语，不留"彩蛋式"提示——让读者的意识真的是在"慢慢生成"。
3. **对比类概念两边都要映射**。讲"ETF 和现货的区别"不能只演一边，解释段落也要把两边的对应都交代清楚。

## 跨工具安装

目录里有三个入口文件，对应三个工具，内容一致。选一个用就行。

### Claude Code

```bash
git clone <this-repo> ~/Projects/concept-fable-skill
ln -s ~/Projects/concept-fable-skill ~/.claude/skills/concept-fable-skill
```

Claude Code 自动发现 `SKILL.md` 的 frontmatter。之后可以：

- 显式：`/concept-fable 黄金ETF和黄金现货的区别`
- 自然语言：「用寓言讲讲 CAP 定理」

### OpenAI Codex

把 `AGENTS.md` 的内容加进你项目根目录的 `AGENTS.md`（或让它通过 `@path` 之类的方式引用——取决于你 Codex 的配置）。

最简单的方式：把这个目录拷贝到项目里，在项目主 `AGENTS.md` 里加一行：

```markdown
## Extensions

See [concept-fable-skill/AGENTS.md](./concept-fable-skill/AGENTS.md) for the `/concept-fable` technique.
```

之后用 `/concept-fable <concept>` 或自然语言「用寓言解释 X」调用。

### Gemini CLI

```bash
# 放在项目根作为主 GEMINI.md
cp concept-fable-skill/GEMINI.md ./GEMINI.md

# 或在已有 GEMINI.md 里引用
echo "See concept-fable-skill/GEMINI.md for the /concept-fable skill." >> GEMINI.md
```

Gemini CLI 启动时读取项目根的 `GEMINI.md`。

### 任何 AI 聊天工具（ChatGPT / Claude.ai / Gemini web / 豆包 / Kimi……）

把 `SKILL.md` 整段贴进系统 prompt 或对话开头。这个 skill 不依赖任何工具能力，纯 prompt engineering。

## 触发词一览

- `/concept-fable <概念或问题>`
- 「用寓言解释 X」/「用故事讲 X」/「用寓言讲清 X 和 Y 的区别」
- 「Askell 寓言法讲 X」/「寓言学习法解释 X」
- 「teach me X via a fable / parable」/「fable-explain X」

## 目录结构

```
concept-fable-skill/
├── SKILL.md      # Claude Code（带 YAML frontmatter 用于自动发现）
├── AGENTS.md     # OpenAI Codex
├── GEMINI.md     # Gemini CLI
└── README.md     # 本文件
```

三个入口文件内容一致，frontmatter 和开头说明不同。

## Credits

方法来源：Anthropic 研究员 Amanda Askell 在一次访谈中分享——让 AI 从某个领域挑研究生水平的概念，用寓言间接讲出来再补一段解释。本 skill 把这个手法**反了过来**：不是让 AI 挑概念，而是由用户主动给出一个具体概念让 AI 讲。这样更适合日常学习场景——你遇到不懂的就丢进来，让它帮你换个角度理解。
