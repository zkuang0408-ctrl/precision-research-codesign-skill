# Precision Research Co-Design

一个用于研究驱动设计共创的 Codex skill：整理多来源证据、区分用户审查与事实验证、形成设计结构，再规划概念或汇报产物。

主要说明见 [SKILL.md](SKILL.md)。`references/` 存放分阶段指南，`assets/` 存放可复用模板，`scripts/` 提供截图、PDF 页面渲染、图片标注、对照图和 Markdown 规划工具。图片工具所需的 Pillow、Playwright、PyMuPDF 为按需安装的依赖；中文标注需要本机有支持相应字符的字体，也可用 `--font` 指定。

运行测试：`python -m unittest discover -s scripts/tests -q`。
