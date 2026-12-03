# scriptorium

[English](README.md) · **简体中文**

*Scriptorium：中世纪修道院里抄写书籍的缮写室。*

`translate-book-zh` 是一个智能体技能（agent skill）——一个文件夹，里面是 `SKILL.md` 和它调用的脚本——可用于 [Claude Code](https://claude.com/claude-code)、[Codex](https://developers.openai.com/codex) 以及其他编程智能体。它把整本英文书——几百页的 PDF，扫描版或带文字层的都可以——译成读来像正式出版译本的高质量简体中文版，在非高峰时段 API 费用约 **每 10 万词 0.2 美元**。

- **质量。** 每本书都有自己的风格说明——体裁、语域、参照的译本、译名传统——附一段用本书真实段落做的示范，随每次请求发出。提示词专门针对翻译腔。
- **便宜。** 在非高峰时段用 DeepSeek 最便宜的模型，每 10 万词约 0.2 美元（一本 20 万词的书约 0.4 美元）。先译一章给你读，全书开译前先估算费用，已完成的部分不会重复付费。
- **前后一致。** 开译之前，所有反复出现的人名和术语先在术语表里定下来，第 150 章和第 1 章用的是同一个译名。续卷直接继承。
- **不漏句、不漏注。** 每一段都检查是否缺段落、缺注码、中文比英文短得不正常，不合格就重译，先整段、再逐段；仍有问题的列出来给你看。
- **审校。** 可选的第二遍把每段初稿连同英文交给一个编辑提示词，修正漏译、误译和术语不一致，改动尽量少。
- **整本书。** 扫描件在本地 OCR；章节、斜体、注释都保留，注释保持链接。产出 HTML、PDF、Word 和 Markdown。

把 PDF 交给你的智能体即可。它会读懂版式，写好风格说明和术语表交你确认，先译第一章给你读，再译完全书。

<p align="center">
  <img src="docs/html-desktop.png" width="720" alt="HTML 版：左侧目录，右侧译文">
</p>

## 目录

- [产出什么](#产出什么)
- [怎么做的](#怎么做的)
- [安装](#安装)
- [使用](#使用)
- [费用和时间](#费用和时间)
- [局限](#局限)
- [不用智能体，直接跑脚本](#不用智能体直接跑脚本)
- [配置](#配置)
- [仓库结构](#仓库结构)

## 产出什么

每本书在 `out/` 下生成：

| 文件 | 内容 |
|---|---|
| `<书名>.zh.html` | 单个网页：目录、适合阅读的排版、正文与注释双向链接、浅色和深色主题、手机可读、可直接打印 |
| `<书名>.zh.pdf` | 由 HTML 打印而成，带书签目录和可点击的注释 |
| `<书名>.zh.docx` | Word 文档，注释是真正的脚注，标题用标题样式（导航窗格可用） |
| `<书名>.zh.md` | Markdown，pandoc 脚注格式 |

完整示例——原书 PDF、智能体写的配置和风格说明、术语表、四种产出——在 [`examples/lamplighter`](examples/lamplighter)。

<p align="center">
  <img src="docs/html-notes.png" width="49%" alt="HTML 版的注释，当前注释高亮">
  <img src="docs/html-mobile-dark.png" width="22%" alt="手机上的 HTML 版，深色主题">
</p>

## 怎么做的

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 340}}}%%
flowchart TD
    A["PDF 放进 pdf/<br/>inspect_pdf.py：有没有文字层，正文和标题的字号"] --> B{有文字层?}
    B -- 没有，是扫描版 --> C["ocr.py：Apple Vision 逐页识别<br/>每页用两种分辨率各读一遍，取读出行数多的"]
    B -->|"有"| D
    C --> D["extract.py → book.json<br/>按 config.json 切出章节和段落，保留斜体，脚注编号挂回正文"]
    D --> E["check.py：段落断在句中的比例、对不上的注码、扫描丢掉的字"]
    E -.->|"数字不对：改 config.json"| D
    E --> F["写 style.md：体裁、语域、译名传统、一段示范<br/>glossary.py 生成术语表，你审一遍"]
    F --> G["translate.py --chapters 1<br/>只译一章，你对照原文读"]
    G -.->|"有系统性问题：改 style.md 或术语表"| F
    G --> H["translate.py 译全书，--notes 译注释<br/>每块校验，不合格自动重译，剩下的列进 problems.txt"]
    H --> I["build.py → HTML · PDF · DOCX · MD<br/>check.py --output 核对注释和注码"]
```

**1. 看清 PDF。** `inspect_pdf.py` 先判断文件有没有文字层，还是只有页面图片。有文字层的，再列出用到的各种字号和每种字号的字数：正文字号、章节标题用的大字号、标注释的小号上标数字，以及大字号的行和它们所在的页码。配置就照这些数字来写，不靠看页面去猜。

**2. 识别扫描件**（仅扫描版）。`ocr.py` 把每一页渲染成图片，用 Apple Vision 在本地免费识别。Vision 偶尔会把两行印刷文字并成一行，悄悄丢掉一部分；在哪种分辨率下出这个问题，每页不一样。所以每页用两种分辨率各读一遍，留下读出行数多的那一遍。它还在页面图片里找脚注上方的那条横线，这是判断脚注从哪里开始最可靠的依据。双栏的书一栏一栏地读，相邻两栏的行不会被并到一起。先识别几页样本，再识别全书；中途停下，再跑会接着做。

**3. 提取结构。** `extract.py` 把 PDF（或 OCR 结果）整理成 `book.json`：部分、带标题的章、段落和注释。这本书具体怎么读，写在 `books/<书名>/config.json` 里：页码范围、哪种字号是章标题、页眉页码在什么位置、脚注怎么编号。被翻页切断的段落重新接上，页眉和页码去掉，斜体保留，正文里的每个注释编号以 `[^n]` 的形式挂到对应的注释上。

**4. 花钱之前先检查。** `check.py` 用数字衡量提取结果。它统计有多少段落断在句子中间（说明段落被切开或行被丢掉）、多少零碎短句，找出没有注释的注码和没有注码指向的注释，标出读起来不像英文的段落；扫描版还会统计 OCR 识别出来、却没进 `book.json` 的词。哪个数字不对，就改配置、重新提取。这一步不花钱，所以可以一直改到数字干净，或者剩下的每一项都弄清楚了原因。另外还要亲眼读几段，因为有些问题只有读才看得出来。

**5. 写风格说明和术语表。** `style.md` 只讲这一本书：它是什么书、谁译的英文，好的中文版应该是什么语域、以哪个已出版的译本为参照，还有谁在叙述、人名按哪种译名传统、斜体表示什么、版式有什么特别之处。最后附一段示范：取 `book.json` 里的真实段落，写出它们应有的中文。它随每次请求发出，模型模仿示范比遵守任何规则都更紧。接着 `glossary.py` 收集书里反复出现的人名和术语：大写的名字、斜体词、带变音符号的词，分几次请求让模型为每一个定下唯一的中文译法。这两份你都要过目，直接改。续卷继承前一卷的术语表；同一部书的另一个版本也可以从它起步。

**6. 先译一章。** `translate.py --dry-run` 先列出全书怎么切分、要花多少钱。然后只译一章并生成文件，你对照英文读。出现系统性的问题，比如某个名字、语域、引号，就改 `style.md` 或术语表，再重译这一章。这是改变方向最便宜的时候。

**7. 译全书。** 每章在段落之间切成约 1,200 个英文词一块。每块发出时带上风格说明、这一块里出现的术语，以及上一块的结尾和它的译文，前后文就能接上。各章并行，同一章的各块按顺序。每次返回都要校验：段落数一致、注码一个不少、中文不比英文短得反常。不合格的块点明问题重发一次，仍不合格的段落逐段重发，最后还有问题的列进 `problems.txt`。每块译完立即保存，中断后从停下的地方继续，已完成的部分不会重复付费。注释随后用同样的方法翻译（`--notes`）。

**8. 生成并检查成品。** `build.py` 组装成书：一个带目录、正文与注释双向链接的 HTML 页面，由它打印出的 PDF，带真正脚注的 Word 文件，以及 Markdown。`check.py --output` 再拿成书里的注释和正文里的注码逐一对照：没有注码指向的注释，就是模型漏掉的注码。它还会列出仍是英文的段落。

### 为什么这样设计

整本书的翻译，出错的方式就那么几种。每一步都是为了堵住其中一种：

| 容易出的问题 | 怎么防 |
|---|---|
| 150 章并行翻译，同一个名字出现三种译法 | 翻译前先从全书生成**术语表**，随每一段一起发给模型。你可以改它；续卷直接继承 |
| 什么书译出来都是一个腔调 | **`style.md`**：针对这一本书的说明——体裁、语域、叙述者、译名传统、斜体的含义——附一段用真实段落做的示范，嵌进每一个提示词 |
| 长段落里模型悄悄漏掉一句话或一个注码 | 每一段都**校验**：段落数、每个 `[^n]` 注码、中文长度与英文长度之比。不合格的整段重译并点明问题，仍不合格的逐段重译；最后还有问题的列进 `problems.txt` |
| PDF 结构读错：页眉混进正文、脚注混进正文、漏掉标题 | 写配置前，**`inspect_pdf.py`** 先读出字号和页眉；花钱之前，**`check.py`** 先量化提取结果（段落断在句中、注释对不上、扫描页边丢字） |
| 没人读过一页，钱已经花在整本书上 | **先译第一章**，你读过之后再译其余部分。所有运行都可续跑，已完成的部分不会重复付费 |

可选的第二遍（`--review`）把每一段连同初稿交给一个编辑提示词，查漏译、误译、术语不一致和翻译腔，改动尽量少。

## 安装

需要：

- **一个编程智能体**，能执行命令行：Claude Code、Codex、WorkBuddy、Cursor 等。
- **Python 3.9+。**
- **一个大模型的 API key**：任何兼容 OpenAI 接口的服务（DeepSeek、OpenAI、通义千问、Kimi、本地部署的模型……）或 Anthropic 都可以。出于费用考虑，推荐用 DeepSeek。
- **macOS，仅扫描版 PDF 需要。** OCR 通过 [`ocrmac`](https://github.com/straussmaximilian/ocrmac) 调用 Apple Vision，本地运行，免费。带文字层的 PDF 在任何系统上都能处理。

```bash
git clone https://github.com/xubing0602/scriptorium.git
pip install -r scriptorium/translate-book-zh/scripts/requirements.txt

# 可选：PDF 和 Word 输出
python -m playwright install chromium
brew install pandoc          # 或 apt install pandoc / choco install pandoc
```

没装 Playwright 或 pandoc 时只是跳过 PDF 和 Word，HTML 和 Markdown 总会生成。

然后把 `translate-book-zh` 文件夹放到你的智能体读取技能的位置。用符号链接，以后 `git pull` 就能更新：

| 智能体 | 技能放在哪里 | 怎么启动 |
|---|---|---|
| Claude Code | `~/.claude/skills/`，或某个项目里的 `.claude/skills/` | 输入 `/translate-book-zh`，或直接说 |
| Codex | `~/.agents/skills/`，或某个项目里的 `.agents/skills/` | 输入 `$translate-book-zh`（或在 `/skills` 里选），或直接说 |
| WorkBuddy | `~/.workbuddy/skills/`，然后重启 WorkBuddy | 说出技能名；如果没出现，到 WorkBuddy 的技能列表里确认 |
| 其他智能体 | 不用放 | 让它先读技能文件（见下） |

```bash
# Claude Code
mkdir -p ~/.claude/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.claude/skills/translate-book-zh
# Codex
mkdir -p ~/.agents/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.agents/skills/translate-book-zh
# WorkBuddy
mkdir -p ~/.workbuddy/skills && ln -s "$PWD/scriptorium/translate-book-zh" ~/.workbuddy/skills/translate-book-zh
```

不支持技能的智能体也能照着做，因为 `SKILL.md` 就是普通的说明文字。请求开头加上一句：

> 先读 `/path/to/scriptorium/translate-book-zh/SKILL.md` 并照着做。把 `~/Downloads/middlemarch.pdf` 翻成中文。

## 使用

在一个空文件夹里打开你的智能体，直接说：

> 帮我把这本扫描版的书翻成中文：`~/books/history-of-tea.pdf`

> Translate `~/Downloads/middlemarch.pdf` into Chinese.

智能体会建好项目文件夹（`pdf/`、`books/`、一个 `.env`），检查 PDF，然后中途停下来等你四次。第一次是 API key（见下一节）；另外三次是该由你做的决定，越早改越便宜：

1. **`style.md`**：这本书是什么、中文该怎么读：语域、可以参照的译本、译名传统、中文书名。
2. **术语表**：每个反复出现的人名和术语的中文。直接改 `books/<书>/glossary.json`。
3. **第一章**：和英文对照着读。之后译完全书（长书约一到三小时，会显示进度和预计剩余时间）。

最后它生成成品、跑最终检查，告诉你 `problems.txt` 里还剩什么（如果有的话）。

还可以让它：加一本续卷（继承第一卷的配置和术语表）、重译某一章、跑审校、重新生成成品、检查已有译本有没有丢注码。

### API key

真正的翻译由脚本完成：脚本用你自己的 key 直接调用大模型 API。这个 key 和你的智能体用的订阅是两回事。智能体负责安排、检查和修正，书的内容由脚本发出去。

key 写在项目文件夹里的 `.env` 文件中。建项目时，智能体会从 [`assets/env.example`](translate-book-zh/assets/env.example) 复制出这个文件。用文本编辑器打开它，填上 `API_KEY`：

```bash
# DeepSeek（默认；非高峰时段每 10 万词约 0.2 美元）。key 在 platform.deepseek.com → API keys 申请
PROVIDER=openai
API_KEY=sk-...
BASE_URL=https://api.deepseek.com
MODEL=deepseek-flash

# 或者 Claude（贵一些）。key 在 console.anthropic.com → API keys 申请
# PROVIDER=anthropic
# API_KEY=sk-ant-...
# MODEL=claude-opus-5
```

用其他兼容 OpenAI 接口的服务时，保持 `PROVIDER=openai`，把 `BASE_URL` 和 `MODEL` 换成那家服务的值。费用估算和运行中的费用只认识 `scripts/common.py` 里 `PRICE` 列出的 DeepSeek 和 Claude 模型；给你用的模型加一行价格，否则只是不显示费用。

key 请自己写进文件，不要贴到对话里。这个技能要求智能体不索要、也不显示任何 key；而对话里输入的内容会发给智能体自己的服务商。每个项目文件夹各有一个 `.env`；如果这个文件夹是 git 仓库，记得把 `.env` 加进 `.gitignore`。

## 费用和时间

以一本 20 万词（约 600 页）的书估算，含正文和注释：

| 模型 | API 费用 | 说明 |
|---|---|---|
| DeepSeek `deepseek-flash` | 非高峰时段约 0.4 美元（每 10 万词约 0.2 美元） | 模板默认；北京时间 00:30–08:30 为非高峰半价时段 |
| DeepSeek `deepseek-v4-pro` | 约 3 美元 | |
| Claude Opus | 15 美元以上 | 开高强度思考会更多 |
| 以上任一加 `--review` | 约 ×2 | |

DeepSeek 一项是实测的每词费用，其余按撰写时的官方单价计算；`translate.py --dry-run` 会在发送任何请求之前给出这本书的估算，运行时也会实时显示已花费用。默认三章并行，整本书约一到三小时。OCR 在本地免费运行，每页几秒。

## 局限

- **只做英译简体中文。** 提示词是针对中文写的（标点、翻译腔、译名传统）。
- **扫描版需要 macOS。** 在 Linux 或 Windows 上，带文字层的 PDF 完全可用。
- **拉丁字母原书。** 用其他文字（天城体、希腊文）印的扫描件无法 OCR；夹杂其他文字的可以过滤掉（`min_wordlike`）。
- **带文字层的 PDF 里的页脚注**，文字层提取器分不出来（尾注可以）。把书当作扫描件处理即可。
- **版式千差万别。** 目前遇到过的版式问题（双栏、每页重新编号的脚注、章末题记而非章首标题）都有对应的配置项，但新书仍可能需要再加一个。提取不对时 `check.py` 会告诉你。
- **成品要读。** 检查能发现漏句漏注，发现不了每一处误译。所以全书开译前先读第一章。

## 不用智能体，直接跑脚本

流水线是普通的 Python；智能体负责的是写 `config.json` 和 `style.md`、判断检查结果、修正发现的问题。这些你也可以自己做。在项目文件夹里：

```bash
S=/path/to/scriptorium/translate-book-zh/scripts
python $S/inspect_pdf.py pdf/book.pdf                 # 文字版还是扫描版？字号、页眉
python $S/ocr.py --book book                          # 仅扫描版
python $S/extract.py --book book && python $S/check.py --book book
python $S/glossary.py --book book                     # 然后改 books/book/glossary.json
python $S/translate.py --book book --chapters 1       # 读一读
python $S/translate.py --book book                    # 其余章节；--notes 译注释
python $S/build.py --book book
python $S/check.py --book book --output
```

每个脚本的全部参数都写在文件开头，也可以 `--help` 查看。配置项见 [`references/config-text.md`](translate-book-zh/references/config-text.md) 和 [`references/config-scan.md`](translate-book-zh/references/config-scan.md)；`style.md` 的写法见 [`references/style-guide.md`](translate-book-zh/references/style-guide.md)。

## 配置

项目文件夹里的 `.env`（模板：[`assets/env.example`](translate-book-zh/assets/env.example)）：

| 变量 | 默认值 | 含义 |
|---|---|---|
| `PROVIDER` | `anthropic` | `openai` 表示任何 OpenAI 兼容接口（DeepSeek），或 `anthropic` |
| `API_KEY` | | 你的 key |
| `BASE_URL` | | DeepSeek 填 `https://api.deepseek.com` |
| `MODEL` | `claude-opus-5` | 例如 `deepseek-flash`、`deepseek-v4-pro` |
| `THINKING` | `on` | `off` 关闭思考（更便宜、更快） |
| `CONCURRENCY` | `3` | 并行翻译的章数 |
| `CHUNK_WORDS` | `1200` | 每次请求的英文词数；回复被截断时调低 |

每本书的文件在 `books/<书>/`：`config.json`（怎么读 PDF）、`style.md`（怎么译）、`glossary.json`（人名和术语）。一本书可以用自己的 `system.md`、`glossary.md` 或 `review.md` 覆盖自带的三个提示词。

## 仓库结构

```
translate-book-zh/           技能本体——放进智能体技能目录的就是这个文件夹
  SKILL.md                   智能体遵循的工作流程
  scripts/                   流水线（inspect、ocr、extract、check、glossary、translate、build）
  prompts/                   翻译、术语表、审校提示词
  references/                文字版和扫描版 PDF 的配置项、style.md 写法、
  assets/env.example
examples/
  lamplighter/               完整示例：PDF、配置、style.md、术语表、成品
  ferryman_scan.pdf          一本带脚注的扫描版小样书
  make_samples.py            重新生成两份样书 PDF（文本为原创）
docs/                        截图
```

## 许可

[MIT](LICENSE)
