# MCL 官网

Mio Craft Launcher（MCL）的官方网站，纯静态页面，由 GitHub Pages 托管。

- 线上地址：https://mioxdmcl.github.io/mcl-website/
- 启动器仓库：https://github.com/mioxdMCL/MCL

## 结构

| 文件 | 说明 |
|---|---|
| `index.html` | 首页：功能介绍、界面预览、下载、常见问题 |
| `changelog.html` | 更新日志 |
| `assets/style.css` | 全站样式（含深色模式） |
| `assets/screen-*.webp` | 启动器界面截图 |
| `robots.txt` / `sitemap.xml` | 搜索引擎抓取配置 |
| `<key>.txt` | IndexNow 校验文件，用于主动通知搜索引擎收录 |

## 本地预览

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 更新下载链接

发布新版本后，需要同步修改：`index.html` 中的版本徽章、下载按钮、版本表格，以及 `changelog.html`、`sitemap.xml` 的 `lastmod`。
