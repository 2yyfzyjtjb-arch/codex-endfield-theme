# ENDFIELD · 协议终端

一套受《明日方舟：终末地》启发的非官方 Codex 界面设计。黑白网格上，黄色标出当前选项、异常延迟和正在执行的操作。

![深色终端，左侧为线框示意图，中央为中继链路报告](terminal.jpg)

[终端源码](preview.html) · [模型选择器源码](model-picker-preview.html)

## 离线体验

解压后用桌面浏览器打开下面任一文件。页面内的对话、模型名称和性能读数均为演示内容。预览不连接账号，不发送输入，也不会改变已安装的应用。

| 文件 | 可以试的操作 |
| --- | --- |
| `preview.html` | 运行「流式代码演示」，查看中继链路图，拖动左下角线框模型，切换明暗主题。 |
| `model-picker-preview.html` | 在 CODEX 和 CHAT 视图间切换，拖动强度推杆，试试快速模式和 LIGHT LAB。 |

## 模型选择器

![带机械推杆的模型选择器与快速模式开关](picker.jpg)

界面使用原生 HTML、CSS、SVG 和 Canvas 绘制。选择器里的档位、速度与模型能力都是交互示例。

## 设计说明

终端中的上下文与缓存仪表盘参考了 [obsidian-prism](https://github.com/RMvdesi/obsidian-prism) 的设计思路。本项目与 OpenAI、鹰角网络及上述项目没有官方关联。
