# 心讯 · 圣诞树

[打开圣诞树](https://1459903247g-design.github.io/xinxun-christmas/)

星光落地，绕着树梢升起。打开相册，圈出一段想留住的回忆，做成挂件挂上树。

- **照片与挂件** 支持照片、视频、透明轮廓挂件和多份挂放。
- **贺卡** 可挑选封面或使用自己的图片，收件人和署名选填。
- **更多** 可以写祝福、切换配色，或取下全部装饰。树上共可放 48 件。
- **手势** 需要允许使用摄像头，画面在本机处理。

## 分享祝福

点「更多 → 分享祝福 → 复制链接」。链接在浏览器中生成，包含祝福语和主题颜色。所有拿到链接的人都能看到这段文字，请勿填写隐私信息。不会上传照片、挂件、贺卡、音乐或视频。链接不依赖后端。

## 数据和隐私

本项目是 GitHub Pages 静态站。照片、视频、挂件和贺卡保存在当前浏览器，打开首页不会把这些内容发给其他访客。清除浏览器数据可能会丢失装饰。使用相册和摄像头时，请尊重他人的隐私。

## 本地运行

在仓库根目录运行 `python -m http.server 8080 --bind 127.0.0.1`，使用支持 WebGL 2 的浏览器访问 `http://127.0.0.1:8080/`。无需打包。GitHub Pages 可从 `main` 分支的根目录发布。

主入口 `index.html` 包含页面样式、WebGL 场景、动画和交互逻辑。可搜索 `createStarlight`、`writeChristmas`、`xm-card-maker`、`xm-charm` 和 `XM_CAP` 定位相关代码。字体和图形模块存放在 `fonts/` 和 `xmas/assets/`。

## 许可和致谢

基于十月的 [Octy-10/xmas](https://github.com/Octy-10/xmas/tree/88eda728a331e36deafcd5948e81aeb0ee06e4bd) 修改，保留原项目 [MIT 许可证](LICENSE)。本版扩展了极光、开场动画、手写标题、贺卡、挂件及装饰管理。仓库中的程序代码按 MIT 许可提供。第三方资源适用各自的许可证。心讯名称和标识不表示对其他发布者的背书。

### 第三方资源

- [MediaPipe Tasks Vision 和 Hand Landmarker](https://github.com/google-ai-edge/mediapipe) 使用 [Apache License 2.0](licenses/apache.txt)。
- 字体及其子集使用 SIL Open Font License 1.1。许可文本见 [Great Vibes](licenses/greatvibes.txt)、[Ma Shan Zheng](licenses/mashanzheng.txt)、[Long Cang](licenses/longcang.txt)、[Pinyon Script](licenses/pinyonscript.txt)、[Archivo](licenses/archivo.txt) 和 [Noto Sans SC](licenses/notosanssc.txt)。
- 随附字形中还保留了以下版本的版权标记。

  - Copyright 2010 The Great Vibes Pro Project Authors (https://github.com/googlefonts/great-vibes)
  - Copyright 2018 The MaShanZheng Project Authors (https://github.com/googlefonts/mashanzheng)
  - Copyright 2018 The LongCang Project Authors (https://github.com/googlefonts/longcang)
  - Copyright 2022 The PinyonScript Project Authors (https://github.com/SorkinType/Pinyon)
  - (c) 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.
