# 家庭保单管理工作台（我的保单管家）

本目录是「我的保单管家」专家的独立目录：入口页、交互演示、专家包与安装说明都在这里。

## 链接

- 专家入口页（GitHub Pages）：https://christhinking.github.io/workbuddy-skills/my-policy-keeper/
- 交互演示：https://christhinking.github.io/workbuddy-skills/my-policy-keeper/demo.html
- 备用镜像（jsDelivr）：https://cdn.jsdelivr.net/gh/ChrisThinking/workbuddy-skills@main/my-policy-keeper/demo.html
- 专家包下载：[`my-policy-keeper.zip`](./my-policy-keeper.zip)（v1.3.0，约 0.5 MB）
- 安装说明：[`专家包安装与试用说明.md`](./专家包安装与试用说明.md)

## 目录文件

| 文件 | 说明 |
|---|---|
| `index.html` | 专家入口页：简介 + 打开演示 / 下载专家包 / 安装说明 |
| `demo.html` | 交互演示页，单文件自包含（约 249 KB，内嵌示例电子保单与打印版 PDF），页面版本 `2026-12-22.4` |
| `my-policy-keeper.zip` | 专家包，供客户下载安装 |
| `专家包安装与试用说明.md` | 客户看得懂的安装口令与试用清单 |

## 关于演示页

- 只读演示：顶部 5 个数字、四个页签（保单台账 / 缴费计划 / 结构分析 / 续保与满期时间轴），页签最后有「简版保单整理（可打印 PDF）」下载按钮，点开一行可看详情与示例电子保单。
- 页面版本见 HTML 内 `<script id="mock-contract">` 的 `version` 字段。
- 如需在自己家的保单上搭同款工作台，请按《家庭保单管理工作台 · 使用步骤》在电脑版 WorkBuddy 里操作，或装专家包带做。

## 更新方式

- 更新演示：直接替换本目录的 `demo.html` 并提交到 `main`，GitHub Pages 约 1 分钟内生效。
- 更新专家包：覆盖同名 zip 与安装说明，并同步更新 `index.html` 里的版本号。

## 版权

© 安妈的小记录 · 保留所有权利。示例数据与页面仅作展示与体验使用。
