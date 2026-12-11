# 钟雨玲 Rain 的个人作品集网站

一个纯静态的单页作品集网站，使用原生 HTML / CSS / JavaScript 编写，无需构建工具，可直接托管在 GitHub Pages。

## 本地预览

在本目录运行任意静态文件服务器，例如：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库，名称建议为 `1211446958-cmd.github.io`（把 `1211446958-cmd` 换成你的 GitHub 用户名）。
2. 把本目录下的所有文件上传到该仓库（`index.html`、`styles.css`、`script.js`、`assets/`、本文件）。
3. 进入仓库 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存。
4. 等待部署完成后，访问 `https://1211446958-cmd.github.io`。

如果仓库名不是 `1211446958-cmd.github.io`，访问地址会是 `https://1211446958-cmd.github.io/仓库名/`。

## 需要你替换的占位内容

- `index.html` 中的 `https://github.com/1211446958-cmd`：改成你的 GitHub 主页地址。
- 邮箱目前使用 `soak910@qq.com`（作品集 PDF 中的主邮箱）；另一份 PPT 中出现的 `1211446958@qq.com` 未放入公开页面，如需要可自行添加。
- 联系电话未放到公开页面，避免公开暴露；如需展示可在联系区块补充。
- 作品卡片链接指向小红书短链，发布前建议逐个点开确认仍有效。

## 内容来源

文案与数据整理自 `雨玲的作品集.pdf`、`雨玲的作品集.pptx`、`新媒体运营作品集-钟雨玲.pptx`。配图取自 PPT 中内嵌的作品截图（个人 vlog、AIGC 视频画面、账号主页、数据后台、品牌合作订单）。

## 文件结构

```
github-portfolio/
├── index.html      # 页面结构与文案
├── styles.css      # 样式与响应式布局
├── script.js       # 菜单、滚动动画、筛选、复制邮箱
├── assets/         # 作品配图
└── README.md       # 本说明
```
