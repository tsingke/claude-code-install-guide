<div align="center">

# Claude Code 国内安装指南

面向中国大陆用户的 Claude Code 本地安装图文教程

从环境准备、Clash Verge 代理安装，到地区限制报错处理与 DeepSeek 接入，覆盖 Windows、macOS 与 Linux。

[![在线教程](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%95%99%E7%A8%8B-%E7%AB%8B%E5%8D%B3%E9%98%85%E8%AF%BB-d97757?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)
[![支持平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows_%7C_macOS_%7C_Linux-2a5e9e?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)
[![模型](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B-DeepSeek_%2B_Claude-1c7a6c?style=for-the-badge)](https://tsingke.github.io/claude-code-install-guide/)

**在线访问：<https://tsingke.github.io/claude-code-install-guide/>**

</div>

![页面预览](assets/hero.png)

## 这份教程包含什么

- **准备工作**：Python、Git、Node.js、cc-switch、Clash Verge 的用途说明与官方下载链接
- **安装 Claude Code**：Windows PowerShell 与 macOS / Linux 命令行安装步骤
- **配置 PATH 并验证安装**：图形界面与命令行两种方式，附验证命令
- **修复地区限制报错**：解释报错原因，通过修改 `.claude.json` 跳过首次启动引导
- **接入 DeepSeek**：使用 cc-switch 切换模型供应商，附手动配置 `settings.json` 的备用方案
- **常见应用场景**：6 个 Claude Code × DeepSeek 实战范例与提问模板
- **常见问题与完成清单**：安装过程中的高频问题排查，以及可逐项勾选的上手清单

## 页面预览

<p align="center">
  <img src="assets/cases.png" alt="实战范例模块" width="72%" />
  <img src="assets/mobile.png" alt="移动端页面" width="21%" />
</p>

页面特性：

- 单文件 HTML，无构建步骤，双击即可在浏览器中打开
- 侧边导航、滚动高亮与阅读进度条
- Windows / macOS / Linux 命令一键切换
- 命令块复制按钮、可交互的完成清单
- 浅色 / 深色主题自适应，支持手机端浏览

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

- 教程中的命令、版本号与界面文字以 Claude Code、Clash Verge、cc-switch 和 DeepSeek 官方最新发布为准。
- 页面中的安装输出、欢迎界面、对话和软件界面均为示意，实际以你的环境为准。
- 本教程仅供学习与交流参考，请遵守所在地区法律法规以及相关软件的服务条款。

## 作者

**tsingke**

- 邮箱：<tsingke@sdnu.edu.cn>
- GitHub：[@tsingke](https://github.com/tsingke)
