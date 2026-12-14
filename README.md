# Profiling 文档

性能分析相关的单页文档集合。纯静态，没有构建步骤，克隆下来直接打开就能看。

## 内容

| 文档 | 说明 |
| --- | --- |
| [昇腾 Profiling 分析速查手册](docs/ascend_profiling_guide.html) | 四项指标、AIC/AIV 数据路径、10 个流水线字段的含义与排查方向、MFU/MBU 阈值判断、官方资料 |

## 目录结构

```
index.html                        首页，按卡片列出所有文档
docs/ascend_profiling_guide.html  文档正文（自带样式，可单独打开）
.nojekyll                         让 GitHub Pages 直接发布静态文件
```

## 本地查看

```powershell
start index.html
# 或直接打开某一篇，并定位到具体字段
start docs/ascend_profiling_guide.html#ai2
```

## 发布到 GitHub Pages

仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存后访问
`https://zhangjinchi0013.github.io/<仓库名>/`。

## 新增一篇文档

1. 把 HTML 放进 `docs/`，保持自带样式（不依赖外部 CSS/JS，单文件最省事）。
2. 在 `index.html` 的 `<main>` 里复制一张卡片，改标题、一句说明和链接。
3. 提交推送即可。

## 约定

- 文案直接陈述事实与结论，不写“下面来看”“接下来学习”这类引导语。
- 页面内链接使用锚点（如 `#ai2`），方便在工单或聊天里直接引用到某个字段。
- 正文里的数字若来自某次具体分析，标明窗口、设备与来源文件，避免被当成通用结论。
