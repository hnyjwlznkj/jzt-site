# 曜暻建站台（jzt-site）

一句话生成网页的 AI 建站工具，AI 能力由智谱 GLM 提供。纯静态，无后端。

- 站点源码：`docs/index.html`（单文件，HTML + CSS + JS 全部内联）
- 部署：GitHub Pages（通过 `.github/workflows/pages.yml` 自动发布）

## 部署步骤

1. 仓库 **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**。
2. 推到 `main` 分支即自动构建发布（也可在 Actions 页手动 Run workflow）。
3. 上线地址：`https://hnyjwlznkj.github.io/jzt-site/`

## 本地预览

```bash
cd docs
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 连接智谱

打开网页 → 右上角「连接智谱」→ 粘自己的 API Key（[免费申请](https://open.bigmodel.cn/usercenter/apikeys)）。
接口地址与模型已内置（`glm-4.6`）。智谱不允许浏览器跨域直连，纯静态站需要配一个转发地址：
把页面上「复制转发代码」得到的 Cloudflare Worker 代码部署掉，把 `https://xxx.workers.dev` 填进「转发地址」。

## 声明

AI 能力由智谱 AI（Zhipu AI）GLM 系列模型提供，经 `open.bigmodel.cn` 调用。生成内容由模型产出，发布前请自行核对。MIT License。
