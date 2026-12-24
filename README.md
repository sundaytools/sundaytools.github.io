# Sunday的小屋

纯静态个人工具与资料合集，托管于 GitHub Pages。页面不使用后端或外部 CDN，各栏目按目录存放，可通过独立地址访问。

## 线上地址

- 首页：https://sundaytools.github.io/
- TRPG 小工具：https://sundaytools.github.io/trpg/
- HO 位整理表：https://sundaytools.github.io/trpg/ho/
- 迪士尼扭曲仙境：https://sundaytools.github.io/disney/
- 扭曲仙境称谓表：https://sundaytools.github.io/disney/title/
- 扭曲仙境剧情文字：https://sundaytools.github.io/disney/story/
- 魔法使的约定：https://sundaytools.github.io/magic-promise/
- 魔法使的约定剧情文字：https://sundaytools.github.io/magic-promise/story/

## 目录结构

```text
.
├── index.html
├── favicon.svg
├── README.md
├── .nojekyll
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── cloud-sync.js
│   ├── sync-endpoint-worker.js
│   ├── sync-endpoint-node.js
│   └── sync-endpoint-jianguoyun.js
├── supabase.sql
├── trpg/
│   ├── index.html
│   └── ho/
│       ├── index.html
│       ├── favicon.svg
│       └── vendor/
│           └── html2canvas.min.js
├── disney/
│   ├── index.html
│   ├── character/
│   │   ├── index.html
│   │   ├── data.js
│   │   └── assets/
│   ├── title/
│   │   ├── index.html
│   │   └── assets/
│   └── story/
│       ├── index.html
│       └── data/
├── magic-promise/
│   ├── index.html
│   └── story/
│       └── index.html
├── ho/
│   └── index.html
└── ho-organizer/
    └── index.html
```
