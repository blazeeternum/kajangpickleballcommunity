# Kajang Pickleball Community 加影匹克球社区

Website: https://blazeeternum.github.io/kajangpickleballcommunity/

This README explains how to add photos to the website.
这份说明教你怎么给网站加照片。

---

## 1. Files in this repo 仓库里的文件

| File / Folder | What it is 说明 |
|---|---|
| `index.html` | The main website. The Gallery section shows only the **first 3 photos** 首页，相册只显示前3张 |
| `gallery.html` | The **full gallery page** with ALL photos (opened by the "View all photos" button) 全部照片页面 |
| `gallery/` | Folder for the **Gallery** photos 相册照片放这里 |
| `hero1.jpg` (or `.png`) | Big photo at the **top** of the website 顶部大图 |
| `about1.jpg` (or `.png`) | Photo in the **About** section 关于我们配图 |
| `README.md` | This guide 本说明 |

> `hero1` and `about1` go **next to `index.html`** (not inside `gallery`).
> `hero1` 和 `about1` 要放在 `index.html` 旁边，**不要**放进 `gallery`。

---

## 2. Photo rules 照片规则

- **Allowed 可用格式:** `.jpg` `.jpeg` `.png` `.webp`
- **Not allowed 不可用:** `.heic` (iPhone photos). Convert to JPG first.
  iPhone: Settings → Camera → Formats → **Most Compatible**.
  iPhone 照片先转 JPG：设置 → 相机 → 格式 → **兼容性最佳**。
- **File size 大小:** keep each photo **under 1 MB** if you can, so the page loads fast on phones.
  Compress at https://squoosh.app or https://tinypng.com
- Filenames must be **lowercase, no spaces, no special characters**.
  文件名用**小写、不要空格、不要特殊符号**。

---

## 2b. Two gallery pages 两个相册页面

- **Home page (`index.html`)** shows only the first **3** photos (`gallery1`, `gallery2`, `gallery3`), then a **View all photos 查看全部照片** button.
  首页只显示前 3 张，然后有「查看全部照片」按钮。
- **Gallery page (`gallery.html`)** shows **all** photos (up to 24 numbered, or up to 60 with any filename).
  相册页显示全部照片。
- You upload photos to the same `gallery` folder. Nothing else to change.
  照片还是上传到同一个 `gallery` 文件夹，不用改别的。
- Upload **both** `index.html` and `gallery.html` to the main level of your repo.
  `index.html` 和 `gallery.html` 两个文件都要上传到仓库主目录。

---

## 3. What to rename 照片要改什么名字

### Gallery photos 相册照片 (the safe way 最稳的方法)

Rename your photos like this, then put them in the `gallery` folder:

| Your photo | Rename to |
|---|---|
| 1st photo | `gallery1.jpg` (or `.png`) |
| 2nd photo | `gallery2.jpg` |
| 3rd photo | `gallery3.jpg` |
| ... | ... |
| 24th photo | `gallery24.jpg` |

- Numbers go from **1 to 24**. Start from 1 and do not skip numbers.
- Use `gallery` + number + extension. Example: `gallery5.jpg`
- Numbered names **always show**, even when GitHub is busy.
  编号命名的照片**一定会显示**，不受 GitHub 限制影响。

Photo captions on the website 相册说明文字:

| Name | Caption |
|---|---|
| `gallery1` | 01 · Group Photo 大合照 |
| `gallery2` | 02 · Action Shot 激战瞬间 |
| `gallery3` | 03 · Fun & Laughs 欢笑时刻 |
| `gallery4` | 04 · First Timers 新手初体验 |
| `gallery5` | 05 · Makan Time 美食时间 |
| `gallery6` | 06 · Our Crew 社区伙伴 |
| `gallery7` and above | No. 7 · Pickleball Fun 球局时光 |

### Top photo and About photo 顶部大图 / 关于配图

| Where it shows | Exact name | Put it in |
|---|---|---|
| Big photo at the top | `hero1.jpg` or `hero1.png` | next to `index.html` |
| About section | `about1.jpg` or `about1.png` | next to `index.html` |

Other names will **not** work for these two. 这两张必须用这个名字。

---

## 4. How to upload on GitHub 怎么上传

### Upload new photos 上传新照片

1. Rename the photos on your computer first (see section 3). 先在电脑上改好名字。
2. Open the repo: https://github.com/blazeeternum/kajangpickleballcommunity
3. For gallery photos, click the **`gallery`** folder. For `hero1` / `about1`, stay on the main page.
4. Click **Add file → Upload files**.
5. Drag your photos in (or click **choose your files**).
6. Scroll down and click **Commit changes**.
7. Wait **1–2 minutes**. Open the website and press **Ctrl + Shift + R** (on phone: close the tab and open it again).

### Replace or delete a photo 换照片 / 删照片

- **Delete:** click the photo in GitHub → click the **`...`** menu (top right) → **Delete file** → **Commit changes**.
- **Replace:** upload a new photo with the **same name**. GitHub will overwrite the old one.
- GitHub **cannot rename** an image file in the browser. To rename, delete it and upload again with the new name.
  GitHub 网页上不能直接给图片改名，要删除后用新名字重新上传。

---

## 5. Photo is not showing? 照片不显示？

Check these in order 按顺序检查:

1. **Is the name correct?** `gallery1.jpg`, not `Gallery 1.JPG` or `IMG_2031.jpg`.
2. **Is the folder `gallery` (lowercase)** and in the main level of the repo?
3. **Is the file a real image?** Click it in GitHub. If you cannot see the picture, upload it again.
4. **Is it HEIC?** Convert to JPG.
5. **Did you wait 1–2 minutes** and refresh with **Ctrl + Shift + R**?
6. **Is GitHub Pages on?** Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/(root)** → Save.
7. Still not working? Press **F12** → **Console** tab → refresh → take a screenshot of any red errors.

---

## 6. Quick edits 快速修改

Open `index.html` on GitHub → click the **pencil icon** → press **Ctrl + F** and search these markers:

| Search for | Change 修改 |
|---|---|
| `[EDIT SESSION]` | day / time / venue / fee 星期几 / 时间 / 地点 / 费用 |
| `[EDIT MAP]` | map and directions 地图与导航 |
| `[EDIT SOCIALS]` | Instagram / TikTok / 小红书 / Threads links |

After editing, click **Commit changes**.

---

## 7. Do not do this 不要这样做

- Do not put photos with spaces or capital letters in the name.
- Do not upload `.heic` files.
- Do not rename `index.html` or `gallery.html` (the website needs these exact names, and they must stay in the same place).
- Do not delete the `gallery` folder.
