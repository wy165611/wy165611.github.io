# wy165611.github.io

> 我的 GitHub Pages 个人站点，用来试验前端页面与小工具。在线访问：https://wy165611.github.io/

## 页面

| 路径 | 内容 |
|---|---|
| [`/`](https://wy165611.github.io/) | 暖色调作品集首页（DevFolio 模板）：关于、专长、作品、联系，支持明暗主题切换 |
| [`/project-dashboard.html`](https://wy165611.github.io/project-dashboard.html) | 作品详情：企业级数字大屏 |
| [`/project-weather.html`](https://wy165611.github.io/project-weather.html) | 作品详情：极简天气应用 |
| [`/project-uilib.html`](https://wy165611.github.io/project-uilib.html) | 作品详情：开源设计组件库 |
| [`/advisor-choice-questionnaire/`](https://wy165611.github.io/advisor-choice-questionnaire/) | 导师选择自我反思问卷：答案自动保存在本机，可导出为 JSON |

## 技术

纯静态 HTML，无需构建：Tailwind CSS（CDN）+ Phosphor Icons + 原生 JavaScript（`app.js`、`style.css`）。推送到 `main` 分支后由 GitHub Pages 自动发布。

本地预览：

```bash
python3 -m http.server 8000   # 然后打开 http://localhost:8000
```

## 说明

- 首页的文案、联系邮箱和社交链接目前仍是模板占位内容。
- 问卷默认只把答案存在浏览器本地；要汇总提交，需要在 `advisor-choice-questionnaire/index.html` 里填入 Apps Script 的 `SUBMISSION_ENDPOINT`。
