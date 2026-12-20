# Resume

单文件静态简历页面，纯 HTML/CSS/JS，无构建步骤，可直接部署到 Cloudflare Pages。

## 改内容

编辑 `index.html`，替换以下占位内容：

| 位置 | 占位 | 说明 |
| --- | --- | --- |
| `<title>` / `og:*` / `<h1>` | `你的姓名` | 姓名与页面标题 |
| `.role` | `你的职位` | 求职方向 |
| `.contact` | 邮箱、电话、城市、GitHub、博客 | 联系方式，`tel:` 链接同步改 |
| `.skills` | 技能标签 | 标签颜色类 `t1`–`t4` 可自由分配 |
| 工作经历 / 项目 / 教育 | 公司名称 A、项目名称、学校名称 | 按时间倒序 |

页面右上角「打印 / 保存 PDF」按钮调用浏览器打印，已内置浅色打印样式。

## 部署到 Cloudflare Pages

1. 登录 Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git。
2. 选择本仓库，分支 `main`。
3. 构建设置：Framework preset 选 `None`，Build command 留空，Build output directory 填 `/`（根目录）。
4. Save and Deploy，之后每次推送 `main` 自动重新部署。

## 本地预览

```bash
python -m http.server 5500
```

打开 http://localhost:5500 。
