# Christmas Tree · v17.6

纯手写、零依赖的单文件圣诞树页面（Canvas 2D）。下载 `index.html` 双击即可打开，也可以直接扔到 GitHub Pages 上。

## 交互

- **拖动**：旋转树体
- **滚轮 / 双指**：缩放
- **点击空白处**：放一朵烟花
- **空格键**：随机再放一朵
- **右下角 ♪**：开关铃儿响叮当（默认静音，浏览器要求用户手势才能出声）

## 部署到 GitHub Pages（网页上传版）

1. 在 GitHub 新建仓库，例如 `christmas-tree`，选 Public。
2. 上传 `index.html` 到仓库根目录（Add file → Upload files）。
3. 仓库 **Settings → Pages**。
4. Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，Save。
5. 等 1～2 分钟，访问 `https://<你的用户名>.github.io/christmas-tree/`。

> 如果仓库名就叫 `<你的用户名>.github.io`，访问地址直接是 `https://<你的用户名>.github.io/`。

## 部署到 GitHub Pages（命令行版）

```bash
git init
git add index.html README.md
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<用户名>/christmas-tree.git
git push -u origin main
```

然后在仓库 Settings → Pages 里把 Source 设为 `main` / root。

## 换成自己的照片

页面上有 6 个圆形相框，挂在金色彩带上，会随树一起旋转，转到背面时自动变暗。

替换方法（不用改代码）：把 `photos/` 里的 `1.jpg` 到 `6.jpg` 换成你自己的图，**文件名保持一致**即可。

- 建议 **正方形**，480×480 或更大，jpg/png 都行（png 记得把文件名改成 `.png` 的同时改 `index.html` 里的 `PHOTO_SRC` 列表）
- 非正方形也能用，程序会居中裁成正方形，人脸尽量放中间
- 想加更多照片：把新图放进去，然后在 `index.html` 里搜索 `PHOTO_SRC`，按格式往下补一行 `'photos/7.jpg',`
- 想减少：删掉 `PHOTO_SRC` 里对应的那一行

## 想改成自己的

- 标题：搜索 `<h1>Merry Christmas</h1>`
- 版本号：搜索 `v17.6`
- 树的尺寸：`TREE` 对象里的 `height`、`radius`、`turns`（圈数）
- 灯的颜色：`PALETTE` 数组，按 RGB 写
- 雪的密度：`buildSnow()` 里的上限 260
- 想换成自己的文案/祝福语：改 `.overlay` 里的两行文字

## 说明

- 不依赖任何 CDN、字体、图片，断网可用。
- 支持手机竖屏、桌面宽屏，已适配高分屏（DPR 上限 2）。
- 兼容现代浏览器（Chrome / Edge / Safari / Firefox 近年版本）。