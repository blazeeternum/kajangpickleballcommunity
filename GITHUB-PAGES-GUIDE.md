# GitHub Pages 上线指南 · Publish Your KPC Website

把这个网站免费发布到 GitHub Pages，之后**每次往 `gallery` 文件夹上传照片，网站就会自动更新**！
Publish this website for free on GitHub Pages — every photo you upload to the `gallery` folder appears on the site automatically!

---

## 第 1 步 · 建仓库 Create a Repository

1. 登录 [github.com](https://github.com)（没有账号就注册一个，免费）
   Sign in to [github.com](https://github.com) (register a free account if needed).
2. 点右上角 **+** → **New repository**
   Click **+** (top right) → **New repository**.
3. 名字随意，例如 `kajang-pickleball` → 选 **Public**（免费 Pages 需要公开仓库）→ **Create**
   Name it anything, e.g. `kajang-pickleball` → choose **Public** → **Create**.

## 第 2 步 · 上传文件 Upload the Files

在新建好的空仓库页面点 **uploading an existing file** 链接，然后：
On the empty repo page click **uploading an existing file**, then:

1. **把 `index.html` 拖进去**（就是 `kajang-pickleball-community.html`，上传前先改名为 `index.html`）
   **Drag `index.html` in** (rename `kajang-pickleball-community.html` to `index.html` first).
2. **建 gallery 文件夹**（二选一）：
   **Create the `gallery` folder** (pick one):
   - 方法 A：在电脑上建一个名为 `gallery` 的文件夹，放入活动照片，把**整个文件夹**拖进上传区
     Method A: make a `gallery` folder on your computer, put photos in, drag the **whole folder** into the upload area.
   - 方法 B：点 **Add file → Create new file**，文件名输入 `gallery/.gitkeep`，GitHub 会自动建文件夹
     Method B: **Add file → Create new file**, type `gallery/.gitkeep` as the filename — GitHub creates the folder.
3. 点 **Commit changes** 提交
   Click **Commit changes**.

> 以后加照片：进入 `gallery` 文件夹 → **Add file → Upload files** → 拖照片 → **Commit**。
> 大约 1 分钟后网站自动更新，**文件名随意，不用改代码！**
> To add photos later: open the `gallery` folder → **Add file → Upload files** → drag photos → **Commit**. The site updates in ~1 minute — **any filename works, no coding!**

## 第 3 步 · 开启 GitHub Pages Turn On GitHub Pages

1. 仓库页面 → **Settings** → 左边栏 **Pages**
   Repo page → **Settings** → **Pages** (left sidebar).
2. **Source**: 选 `Deploy from a branch` · **Branch**: `main` · **Folder**: `/ (root)` → **Save**
   **Source**: `Deploy from a branch` · **Branch**: `main` · **Folder**: `/ (root)` → **Save**.
3. 等 1–2 分钟，刷新后会显示网址：
   Wait 1–2 minutes, the page will show your URL:

```
https://你的用户名.github.io/仓库名/
https://YOUR-USERNAME.github.io/REPO-NAME/
```

打开就是你的网站！把这个链接放进 Instagram 简介里即可。
That's your website! Put the link in your Instagram bio.

---

## 文件结构一览 File Structure

```
仓库 repo/
├── index.html          ← 网站本体 the website (rename first!)
├── hero1.jpg           ← 可选：顶部大图 optional hero photo
├── about1.jpg          ← 可选：关于我们配图 optional about photo
└── gallery/            ← 活动照片都放这里 event photos go here
    ├── 1-决赛日.jpg
    ├── Fun Day 大合照.jpg
    └── IMG_20260115.jpg   ← 文件名随意 any filename works
```

## 小贴士 Tips

- **照片格式**：用 JPG / PNG / WEBP。iPhone 的 HEIC 格式不会显示（设置 → 相机 → 格式 → 兼容性最佳）。
  **Formats**: JPG / PNG / WEBP. iPhone HEIC won't display (Settings → Camera → Formats → Most Compatible).
- **照片说明**：文件名会变成照片下方的说明文字（`决赛日.jpg` → "决赛日"）。
  **Captions**: the filename becomes the photo caption.
- **排列顺序**：按文件名排序；想控制顺序可在文件名前加 `1-` `2-` `3-`。
  **Order**: photos sort by filename; add `1-` `2-` `3-` prefixes to control it.
- **照片大小**：建议每张 2MB 以内，网页加载更快。
  **Size**: keep photos under ~2MB each for fast loading.
- **主图 hero1.jpg / about1.jpg**：放在 `index.html` 旁边（仓库根目录），不要放进 gallery 文件夹。
  **Hero photos**: place next to `index.html` (repo root), NOT inside the gallery folder.

## 疑难排查 Troubleshooting

| 问题 Problem | 检查 Check |
| --- | --- |
| 网址 404 | 文件必须叫 `index.html`；Pages 设置 Branch=`main`, Folder=`/ (root)`；等 1–2 分钟 |
| 照片不显示 Photos missing | 文件夹名必须是小写 `gallery`；照片是 JPG/PNG/WEBP 吗？ |
| 刚上传还没显示 Not showing yet | GitHub Pages 重建约需 1 分钟，刷新重试 Refresh after ~1 min |
| 仓库必须 Public | 免费 Pages 只支持公开仓库 Free Pages requires a public repo |
