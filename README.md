<div align="center">

# Claude Code 国内安装指南

面向中国大陆用户的 Claude Code 中文系统教程

从环境准备、Clash Verge 代理安装、地区限制修复与 DeepSeek 接入，到命令速查、模型切换与思考强度、上下文管理、Skills 与 MCP 扩展，再到通用实战范例与面向本科生、研究生的校园场景，适用于 Windows、macOS 和 Linux。

[![在线教程](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%95%99%E7%A8%8B-%E7%AB%8B%E5%8D%B3%E9%98%85%E8%AF%BB-d97757?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)
[![支持平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows_%7C_macOS_%7C_Linux-2a5e9e?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)
[![模型](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B-DeepSeek_%2B_Claude-1c7a6c?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)

**在线访问：<https://tsingke.github.io/claude-code-install-guide/>**

</div>

![页面预览](assets/hero.png)

## 教程内容

教程按五个模块组织，共 15 个章节：

| 模块 | 章节 | 内容 |
| --- | --- | --- |
| 01 安装接入 | 1.1 – 1.7 | 全景图、准备工作（含官方下载链接）、安装 Claude Code、配置 PATH、验证安装、修复地区限制报错、用 cc-switch 接入 DeepSeek |
| 02 基础操作 | 2.1 – 2.2 | 开始第一个对话；常用命令与进阶命令速查（启动与会话、模型与思考、上下文管理、项目与开发、扩展与集成、常用快捷键） |
| 03 进阶技巧 | 3.1 – 3.2 | 模型切换与思考强度（`/model`、`/effort`、DeepSeek 模型名称对照）；上下文管理：恢复、压缩、自动压缩与回退 |
| 04 能力扩展 | 4.1 – 4.2 | Skills 技能的安装方式、编写示例、推荐技能与资源；MCP 的配置范围、添加与管理命令、常用服务器与资源 |
| 05 应用实战 | 5.1 – 5.2 | 6 个 Claude Code × DeepSeek 通用实战范例；面向本科生与研究生的 10 个校园场景（课程作业、课程设计、算法学习、论文复现、科研数据、LaTeX 写作、文献综述、组会汇报、英文润色等） |
| 参考 | — | 常见问题与排错、可交互的完成清单 |

## 页面预览

![模型切换与思考强度](assets/models.png)

![校园场景](assets/campus.png)

<p align="center">
  <img src="assets/cases.png" alt="实战范例模块" width="72%" />
  <img src="assets/mobile.png" alt="移动端页面" width="21%" />
</p>

页面特性：

- 单文件 HTML，无构建步骤，双击即可在浏览器中打开
- 五个模块分组导航，十进制章节编号（1.1 – 5.1），滚动高亮与阅读进度条
- 模块标题使用独立色块与配色，普通小标题、提示框、终端代码块层级清晰
- Windows / macOS / Linux 命令一键切换，命令块支持复制
- 浅色 / 深色主题自适应，支持手机端浏览
- 12 项可交互的完成清单，进度保存在当前浏览器中

## 快速开始

**方式一：在线阅读**

直接访问 GitHub Pages 页面：

<https://tsingke.github.io/claude-code-install-guide/>

**方式二：本地打开**

```bash
git clone https://github.com/tsingke/claude-code-install-guide.git
cd claude-code-install-guide
python -m http.server 8000
```

然后访问 <http://localhost:8000>，也可以直接双击 `index.html` 打开。

## 目录结构

```text
.
├── index.html      # 教程页面（单文件，GitHub Pages 入口）
├── assets/         # README 预览图与社交分享图片
├── README.md
└── .nojekyll       # 跳过 Jekyll 构建，直接发布静态页面
```

## 说明

- 教程中的命令、模型名称、版本号与界面文字以 Claude Code、Clash Verge、cc-switch 和 DeepSeek 官方最新发布为准。
- 页面中的安装输出、欢迎界面、对话和软件界面均为示意，实际以你的环境为准。
- 本教程仅供学习与交流参考，请遵守所在地区法律法规以及相关软件的服务条款。

## 作者

**tsingke**

- 邮箱：<tsingke@sdnu.edu.cn>
- GitHub：[@tsingke](https://github.com/tsingke)
