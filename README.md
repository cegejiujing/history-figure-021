# 021 在线版

- 这个目录可以原样作为静态站点的根目录（与 001 相同：GitHub Pages，main 分支根目录，带 `.nojekyll`，全部用相对路径）。
- 首屏加载 HTML、苏轼插画和首屏字体，共 8 个请求、562,630 字节。完整答完一卷共 17 个请求、2,254,207 字节。其余人物的插画和分享卡用图都按需加载。
- 缓存：`assets/` 下的文件可以设 `Cache-Control: max-age=31536000, immutable`，`index.html` 设短缓存。
- 重新生成：在 `网页/` 下运行 `python3 build.py`，离线版和在线版会一起输出。
- 本地测试：`python3 -m http.server`，然后 `QUIZ_URL=http://127.0.0.1:PORT/index.html node scripts/check_flow.cjs`，以及 `node scripts/check_delivery.cjs`。
