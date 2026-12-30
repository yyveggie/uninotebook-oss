<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/uninotebook-dark.svg">
    <img src="docs/logo/uninotebook-light.svg" alt="UniNotebook" width="500">
  </picture>
</p>

<h1 align="center">跑在你电脑上的开源版 NotebookLM。</h1>

<p align="center">
  把论文、教材和网页变成可以对话、可以复习的学习材料。<br>
  用你自己的 API Key，不用注册，也不用登录。
</p>

<p align="center">
  <b>简体中文</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="#快速开始"><img alt="快速开始" src="https://img.shields.io/badge/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B-2f8f6b?style=for-the-badge"></a>
</p>

![文档工作台](docs/screenshots/workspace.png)

这个项目从后端、前端到测试，主要由 Claude Opus 4.8 完成。产品思路来自 Google NotebookLM。

## 功能

- **文档问答**：上传 PDF、Word，或者粘贴网页链接、文本，围绕内容提问。回答标注出处，一个对话里可以同时引用多份来源。
- **学习工具**：思维导图、闪卡、测验、重点提炼、深度报告，以及基于文档的模拟面试。生成结果都留在「我的记录」里。
- **知识网络**：从全部文档中抽取术语，按共同出现的关系连成一张图。「知识间隙」找出彼此缺少联系的知识群，「灵感生成」把相距很远的概念连成一个新想法。
- **创作空间**：选中一段文字，让 AI 改写、扩写、缩写、翻译或改成学术腔，逐段决定采纳还是放弃。
- **文本仿写**：给一段范文，把你的文字改成同样的风格。
- **论文转 PPT、学术海报、播客**：需要额外的依赖和 Key，见下文。

第一次打开时，工作台里已经放好三篇示例文档，摘要、思维导图、闪卡和测验都已生成。不填 Key 也能先看一遍。

## 快速开始

需要 Python 3.10+ 和 Node.js 18+。

```bash
git clone https://github.com/yyveggie/uninotebook-oss.git
cd uninotebook-oss
python -m venv .venv
source .venv/bin/activate          # Windows：.venv\Scripts\activate
pip install -r requirements.txt    # 国内网络可加 -i https://pypi.tuna.tsinghua.edu.cn/simple
python run.py
```

浏览器会自动打开 <http://127.0.0.1:8000>。不需要注册或登录，第一次运行时会自动构建前端。

然后点右上角的头像，打开**设置**：

| 配置项 | 用途 | |
|---|---|---|
| 对话模型 | 通义千问、Kimi、DeepSeek 或任意 OpenAI 兼容端点（包括 Ollama、LM Studio），选一个即可 | 必需 |
| 向量模型 | 检索上传的文档 | 上传文档时必需 |
| 图像生成 | 论文转 PPT、学术海报 | 可选 |
| 百炼语音与联网研究 | 播客、联网研究 | 可选 |

每个模型都可以测试连接。设置页同时列出每项功能当前能否使用、还缺什么，支持中文和 English。

## 截图

**知识网络**：所有文档里的术语连成一张图。

![知识网络](docs/screenshots/knowledge-network.png)

**创作空间**：选中段落让 AI 修改，逐段决定采纳还是放弃。

![创作空间](docs/screenshots/writing-studio.png)

**测验与闪卡**

![测验与闪卡](docs/screenshots/study-tools.png)

**思维导图**

![思维导图](docs/screenshots/mindmap.png)

**学术海报**：需要图像生成 Key 和可选依赖。

![学术海报](docs/screenshots/poster.png)

## 可选依赖

核心安装不含重型依赖，用到时再装：

```bash
pip install -e ".[parsing]"    # 表格、公式等复杂版面解析，另需 poppler
pip install -e ".[ppt]"        # 论文转 PPT
pip install -e ".[poster]"     # 学术海报
pip install -e ".[podcast]"    # 播客，另需 ffmpeg
pip install -e ".[research]"   # 联网研究
pip install -e ".[pymupdf]"    # 更快的 PDF 解析
```

PDF 默认用 pypdf（BSD 许可）解析。PyMuPDF 采用 AGPL-3.0 许可，个人使用没有问题；如果要把本项目用于不开源的网络服务，可能需要另购商业授权，所以它不在默认依赖里。

## 许可证

[MIT](LICENSE)
