# jeffgong512.github.io

个人静态站点，托管于 GitHub Pages：收录 CPU 内存模型、C 多线程并发、本地大模型部署等技术笔记，以及一份改编自孩子手绘的英文绘本。

**在线阅读：** <https://jeffgong512.github.io/>

## 页面一览

| 页面 | 内容 |
| --- | --- |
| [index.html](index.html) | 首页导航，支持关键词搜索与分类筛选 |
| [cpu-reordering.html](cpu-reordering.html) | CPU 乱序执行与内存屏障：store buffer、Peterson 失效、C11 atomics 与硬件屏障 |
| [c-data-race.html](c-data-race.html) | C 语言多线程共享变量递增：数据竞争、更新丢失与互斥锁 / 原子操作 / 信号量修复 |
| [c-deadlock.html](c-deadlock.html) | C 语言多线程多锁死锁：四个必要条件、锁顺序陷阱、预防策略与现场排查 |
| [lockfree-list.html](lockfree-list.html) | 多线程遍历单向链表不加锁的风险（标准版） |
| [lockfree-visual.html](lockfree-visual.html) | 无锁遍历风险的图文版，含示意图 |
| [llm-compare.html](llm-compare.html) | Open Notebook 与 AnythingLLM 部署对比：模型接入、离线方案、隐私边界与选型 |
| [petey.html](petey.html) | Petey 英文绘本：小猫 Petey 遇见内裤队长，支持翻页与朗读 |

## 特点

- **纯静态**：由 HTML / CSS / JavaScript 编写，无需构建步骤、无外部依赖。
- **单文件页面**：每个页面独立成文件，样式与脚本内联，克隆后双击即可打开。
- **响应式布局**：适配桌面与移动端。
- **站内检索**：首页可按标题、主题和关键词搜索，并按分类筛选。

## 本地预览

直接双击打开 `index.html` 即可，或起一个本地静态服务器：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000/
```

## 目录结构

```text
.
├── index.html              # 首页导航
├── cpu-reordering.html     # 技术报告
├── c-data-race.html
├── c-deadlock.html
├── lockfree-list.html
├── lockfree-visual.html
├── llm-compare.html
├── petey.html              # 英文绘本
└── README.md
```

## 新增页面

1. 新建一个独立的 `xxx.html`。
2. 在 `index.html` 的 `.grid` 中按照现有格式增加一张卡片，填写分类、关键词、标题和描述。
3. 如果是新分类，在 `.filters` 中增加筛选按钮，并同步更新各处计数。

## 说明

本仓库为个人学习与分享用途。
