# GPU 术语表中文站点部署文档

本文档说明如何把本仓库发布为公开的中文 GPU 术语表站点。当前项目使用 **MkDocs + Material for MkDocs** 构建，源码目录为 `gpu-glossary/`，构建产物目录为 `site/`。

## 1. 仓库结构

```text
.
├── .readthedocs.yaml          # Read the Docs 构建配置
├── mkdocs.yml                 # MkDocs 站点配置与导航
├── requirements.txt           # Python 构建依赖
├── README.md                  # 项目介绍
├── DEPLOYMENT.md              # 部署说明
├── LICENSE                    # 仓库配置/脚本许可证
└── gpu-glossary/
    ├── index.md               # 文档首页
    ├── *.md                   # 中文术语表内容
    ├── assets/images/         # 本地 SVG 图片资源
    ├── assets/stylesheets/    # 自定义站点样式
    └── LICENSE                # 文档内容许可证（CC BY 4.0）
```

## 2. 本地预览

建议先在本地确认页面、目录和图片都正常。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

默认访问：

```text
http://127.0.0.1:8000/
```

如果端口被占用：

```bash
mkdocs serve -a 127.0.0.1:8001
```

然后访问：

```text
http://127.0.0.1:8001/
```

## 3. 本地构建检查

提交前建议执行严格构建：

```bash
mkdocs build --strict
```

构建成功后会生成：

```text
site/
```

`site/` 是静态站点产物，已经在 `.gitignore` 中忽略，通常不需要提交到 GitHub。

## 4. 推送到自己的 GitHub 仓库

在 GitHub 上新建一个空仓库，例如：

```text
gpu-glossary-zh
```

然后在本地执行：

```bash
git init
git add .
git commit -m "Initial Chinese GPU glossary site"
git branch -M main
git remote add origin https://github.com/<你的 GitHub 用户名>/gpu-glossary-zh.git
git push -u origin main
```

如果你使用 SSH：

```bash
git remote add origin git@github.com:<你的 GitHub 用户名>/gpu-glossary-zh.git
git push -u origin main
```

## 5. 部署到 Read the Docs

仓库已经包含 `.readthedocs.yaml`，Read the Docs 会自动使用 `mkdocs.yml` 构建。

步骤：

1. 登录 Read the Docs。
2. 选择 **Import a Project**。
3. 选择你刚推送的 GitHub 仓库。
4. 项目名称建议使用：

   ```text
   gpu-glossary-zh
   ```

5. 创建项目后触发构建。
6. 构建成功后访问：

   ```text
   https://gpu-glossary-zh.readthedocs.io/
   ```

如果你使用了其他项目名，访问地址会变为：

```text
https://<你的 Read the Docs 项目名>.readthedocs.io/
```

## 6. 部署到通用前端平台

如果部署到 Vercel、Netlify、Cloudflare Pages 等静态站点平台，使用以下通用配置：

```text
Install command: pip install -r requirements.txt
Build command: mkdocs build --strict
Output directory: site
```

如果平台需要指定 Python 版本，建议使用：

```text
Python 3.12
```

如果平台默认没有 Python/MkDocs 环境，可以改用 Docker 或 CI 先构建 `site/`，再把 `site/` 作为纯静态目录发布。

## 7. 部署到 GitHub Pages

可以使用 GitHub Actions 自动构建并发布到 GitHub Pages。新建文件：

```text
.github/workflows/deploy.yml
```

内容如下：

```yaml
name: Deploy MkDocs to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Build site
        run: mkdocs build --strict

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: site

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

然后在 GitHub 仓库设置中打开：

```text
Settings → Pages → Build and deployment → Source: GitHub Actions
```

之后每次推送到 `main` 分支都会自动构建和发布。

## 8. 开源发布前检查清单

发布前建议检查：

- [ ] `mkdocs build --strict` 可以成功运行。
- [ ] 首页、左侧目录、搜索、图片显示正常。
- [ ] `README.md` 中的 GitHub 仓库地址已改成你自己的地址。
- [ ] `mkdocs.yml` 中的 `repo_url` 已改成你自己的 GitHub 仓库地址。
- [ ] Read the Docs 或前端平台的公开访问 URL 已写回 `README.md`。
- [ ] 保留 `LICENSE` 和 `gpu-glossary/LICENSE`，并在 README 中保留原项目 attribution。

## 9. 许可证与署名

- `gpu-glossary/` 下的文档内容遵循 CC BY 4.0。
- 仓库中的配置、样式和辅助文件遵循 MIT License。
- 本项目是 Modal GPU Glossary 的中文翻译版本，公开发布时请保留对原项目的署名链接。
