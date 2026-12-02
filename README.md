# 高数巅峰对决 · 高等数学知识竞赛

一个可直接部署的静态网站，包含 150 道高等数学选择题。

## 在线访问

https://cyrene11-12.github.io/gaoshu-arena/

GitHub 仓库：https://github.com/Cyrene11-12/gaoshu-arena

## 功能

- 6 个知识模块：极限、导数与微分、不定积分、定积分、多元函数微分学、无穷级数与微分方程
- 三种模式：单人练习、双人同屏对战、人机对战
- 双人模式支持自由时限（5～300 秒）和无限时间
- 人机模式支持自由设置本题时限，机器按等级时间表与正确率作答
- 教材风公式排版（KaTeX，字体与脚本全部内嵌）
- 每题即时判分、详细解析、逐题回顾
- 比赛记录保存在浏览器本地，可导出 JSON
- 完全静态、无后端、无外部网络请求

## 本地运行

最简单的方式是直接双击 `index.html`。

如果希望通过本地网址访问，在项目目录执行：

```bash
python -m http.server 8080
```

然后打开：

```text
http://127.0.0.1:8080/
```

也可以使用任意静态文件服务器，例如：

```bash
npx serve .
```

## 部署

这是一个纯静态网站，无需构建。

把整个目录（至少包含 `index.html`）上传到任意静态托管服务即可：

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel
- 任意支持静态文件的 Web 服务器

如果使用 GitHub Pages，把 `index.html` 放在仓库根目录或 `docs/` 目录，然后在仓库设置中启用 Pages 即可。

## 文件结构

```text
gaoshu-arena/
├─ index.html   # 完整网站（样式、脚本、题库、字体均内嵌）
└─ README.md
```

## 说明

- 比赛记录使用浏览器 `localStorage` 保存，不同域名/端口之间互不共享。
- `index.html` 可以单独拷贝使用；直接打开或放到服务器上都能运行。
