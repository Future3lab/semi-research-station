# 半导体研究站 · Semi Research Station

Tom 的半导体行业互动深度档案。三层结构(科普 → 行业 → 投资视角),六大环节(CPU / GPU / 内存 / 晶圆代工 / 设备 / 封装),外加顶层投资视角。

单文件、自托管、浏览器即用。真实交互,而非静态截图。所有数据为 **2026-05-21** 截止的网络检索结果,每个数字都带置信度标签与来源 URL。

## 本地运行

```bash
cd semi-research-site
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

无构建步骤。Tailwind、GSAP、D3、Alpine、Lucide、Fontshare 字体全部 CDN 加载。

## 文件结构

```
index.html                    # 主站(单文件)
data/research-snapshot.json   # 结构化数据 + 来源
DATA_SOURCES.md               # 人类可读来源表
QUARTERLY_UPDATE_PROMPT.md    # 3 个月后粘贴到 Claude / ChatGPT 用于刷数据
README.md
```

## 数据刷新(每 3 个月一次)

打开 `QUARTERLY_UPDATE_PROMPT.md`,把内容复制到一个新的 Claude / ChatGPT 会话,然后把当前的 `data/research-snapshot.json` 粘贴在后面。模型会返回一份新的 JSON 和更新后的来源表。

## 设计原则

1. **数据完整性第一。** 每个数字都有来源 URL。来源冲突时显示为区间,并标注分歧。
2. **周期意识。** 每颗芯片 / 每家公司都标注当前所处的周期阶段。
3. **交互必须回答一个具体问题。** 不做装饰性动画。
4. **拒绝白底紫色渐变。拒绝 Inter 字体。** 暗色技术档案审美 —— 蚀刻、克制、精致。

## 免责声明

本站为研究记录,不构成投资建议。决策前请自行核验。
