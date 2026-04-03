# Personal Homepage (AI Agent)

一个可直接上线的静态个人主页模板，适合投递 AI Agent / LLM Engineer 岗位。

## 本地预览

在该目录启动一个静态服务（任选其一）：

```powershell
cd E:\codex\personal-homepage
python -m http.server 8080
```

浏览器打开 `http://localhost:8080`。

## 你需要先改的内容

编辑 `index.html` 里的这些占位信息：

- `YOUR NAME`
- `yourname@email.com`
- `github.com/yourname`
- `linkedin.com/in/yourname`
- Hero 与 About 文案
- Projects 项目描述（替换成真实项目和指标）

## 上线方式 A: Vercel（推荐）

1. 把 `E:\codex\personal-homepage` 推到 GitHub 仓库。
2. 登录 [Vercel](https://vercel.com/)，点击 `Add New -> Project`。
3. 导入你的仓库，Framework 选 `Other` 或保持默认。
4. Build Command 留空，Output Directory 留空（静态站点）。
5. 点 `Deploy`，约 1 分钟获得线上链接。

## 上线方式 B: GitHub Pages

1. 仓库名可用 `yourname.github.io`（可直接作为主页域名）。
2. 推送代码到默认分支（`main`）。
3. GitHub 仓库 `Settings -> Pages`：
   - Source: `Deploy from a branch`
   - Branch: `main` + `/ (root)`
4. 保存后等待 1-3 分钟生效。

## 可选优化

- 绑定自定义域名（Vercel 或 GitHub Pages 均支持）
- 接入统计（Plausible/GA）
- 加入博客或项目详情页
