# Merry Christmas · 粒子圣诞树 v18

纯 Canvas 2D 手写的粒子圣诞树：几千个发光粒子沿螺旋线绕成锥体，加上低分辨率辉光叠加、玻璃气泡挂饰、手写体标题。零框架、零构建，`index.html` 双击就能看。

## 交互

- 进页面：几千个粒子从四周聚拢成树（约 2.4 秒）
- 移动鼠标 / 手指：把附近粒子推开，树会散开又复原
- 左下角 ＋照片：选本地图片，直接放进空着的玻璃气泡（只在当前这次打开有效，刷新恢复）
- 拖动：旋转树体
- 滚轮 / 双指：缩放
- 点击空白处：放一朵烟花
- 空格键：随机再放一朵
- 右下角 ♪：开关《Jingle Bells》铃声（默认静音）

## 想改的地方

| 想要的效果 | 改哪里 |
| --- | --- |
| 树的疏密 | `STRANDS`（螺旋线数量）、`PER_STRAND`（每条线上粒子数） |
| 树的胖瘦 / 高矮 | `TREE.radius`、`TREE.height` |
| 缠绕圈数 | `TREE.turns`，越大线圈越密 |
| 粒子配色 | `palette` 数组，`[r,g,b]` |
| 辉光强度 | `ctx.globalAlpha = 0.5`（bloom 叠加处）和 `sizeMul` |
| 气泡数量 / 大小 | `buildBubbles()` 里的 `n` 与 `r` |
| 气泡颜色 | `BUBBLE_COLORS` |
| 标题文字 | `<h1>Merry Christmas</h1>` |
| 关掉照片、只留玻璃球 | `const USE_PHOTOS = true;` 改成 `false` |

## 关于照片

页面里有 9 个气泡，前 3 个气泡里嵌了照片（`photos/1.jpg`～`photos/3.jpg`），后面是纯玻璃球。

- 换图：替换 `photos/` 里的 `1.jpg` ~ `6.jpg`，文件名保持一致
- 建议正方形，480×480 以上，非正方形会自动居中裁切
- 想多放照片：改 `buildBubbles()` 里 `i < 3` 的数字，并在 `PHOTO_SRC` 里补上路径

## 部署（GitHub Pages）

仓库根目录放 `index.html`，仓库 Settings → Pages，Source 选 `main` / root，保存后一两分钟生效。

```bash
git add -A
git commit -m "update"
git push
```

## 兼容性

Chrome / Edge / Safari / Firefox 近两年版本。标题用手写体 `Great Vibes`，从 Google Fonts 加载，加载不到时回退到系统手写字体。
