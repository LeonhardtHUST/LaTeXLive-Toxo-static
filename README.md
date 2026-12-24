# LaTeXLive - 在线 LaTeX 公式编辑器

基于「[妈叔出品 - 在线 LaTeX 公式编辑器](https://www.latexlive.com)」修改而来。

**包含AI编程的内容，请注意**

## 项目简介

一个功能丰富的在线 LaTeX 公式编辑器，基于 MathJax 实现即时渲染。

主要功能：
- 图像公式识别（Mathpix / ONNX 本地识别）
- 支持导出 SVG、PNG、JPG、MathML、SVGCode
- 支持 physics、mhchem、unicode 等常用扩展宏包
- 所见即所得的实时编辑体验

## 更新

- 适配本地化部署，调整了资源路径和构建配置
- 集成 ONNX 本地公式识别模型，减少对第三方 API 的依赖
- 优化前端构建流程，产出可直接部署的静态资源

## 关于本仓库

本仓库（`static` 分支）存放的是 **构建后的静态文件**，可直接部署到任意静态文件服务器或 CDN。源码见`main`分支。

目录结构：
- `index.html` — 编辑器页面
- `readme.html` — 帮助文档页面
- `publish/` — Webpack 打包后的 bundle 文件
- `css/` — 样式文件
- `js/` — 未打包的公共脚本及模块源码（仅供参考）
- `img/` — 图片资源
- `models/` — ONNX 公式识别模型文件（Git LFS 管理）
- `lib/` — 第三方库

## 本地预览（必须使用 HTTP）

由于页面中使用了 `type="module"`，直接用 `file://` 打开会触发浏览器的 CORS 限制，导致脚本加载失败。

推荐两种方式：

### 方式一：使用脚本一键启动

双击 `serve.bat`，然后在浏览器中打开：

```
http://127.0.0.1:8000/index.html
```

### 方式二：手动启动

在项目根目录执行：

```
py -m http.server 8000
```

然后打开：

```
http://127.0.0.1:8000/index.html
```

## 本分支的许可

本分支中 LeonhardtHUST 自有的新增或修改部分采用 [LyPL-NA v1](LICENSE-LyPL.md)，适用范围见 [NOTICE-LyPL.md](NOTICE-LyPL.md)。上游及其他作者的材料仍适用[原许可证](LICENSE)及各自许可；此前的有效授权不受影响。
