# workbuddy-skills

安妈的小记录的 WorkBuddy 专家、交互演示与安装包仓库，用 GitHub Pages 托管。

**总入口：** https://workbuddy-skills.pages.dev/ （主站 Cloudflare Pages，对应本仓库根目录；GitHub Pages 地址 `https://christhinking.github.io/workbuddy-skills/` 同样可用）

## 目录约定

每个专家一个独立目录，未来新增专家只需再加一个目录：

```
.
├── index.html                     # 总入口：列出所有专家目录（卡片链到 /<专家目录>/）
├── README.md                      # 本说明
├── .nojekyll                      # 关闭 Jekyll，静态文件原样发布
└── <专家目录>/                     # 例：my-policy-keeper/
    ├── index.html                 # 该专家入口页：简介 + 打开演示 / 下载专家包 / 安装说明
    ├── demo.html                  # 交互演示页（GitHub Pages 直接访问）
    ├── README.md                  # 该专家的说明与全部链接
    ├── <专家目录>.zip              # 专家包，供客户下载安装
    └── 专家包安装与试用说明.md       # 客户看得懂的安装与试用说明
```

## 当前目录

| 目录 | 专家 | 入口页 | 演示页 | 专家包 |
|---|---|---|---|---|
| [`my-policy-keeper/`](./my-policy-keeper/) | 家庭保单管理工作台（我的保单管家） | [index.html](./my-policy-keeper/index.html) | [demo.html](./my-policy-keeper/demo.html) | [`my-policy-keeper.zip`](./my-policy-keeper/my-policy-keeper.zip) |

## 更新方式

- 更新演示：直接替换对应目录里的 `demo.html` 并提交到 `main`，约 1 分钟生效。
- 更新专家包：覆盖同名 zip 与安装说明，并同步修改该目录 `index.html` 里的版本号。
- 新增专家：新建 `<专家目录>/`，放入上面约定的文件，并在根目录 `index.html` 增加一张卡片。

## 镜像（jsDelivr）

路径同样沿用目录结构，主站不通时可作备用：
`https://cdn.jsdelivr.net/gh/ChrisThinking/workbuddy-skills@main/my-policy-keeper/demo.html`

## 版权

© 安妈的小记录 · 保留所有权利。示例数据与页面仅作展示与体验使用。
