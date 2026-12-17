# ZhihuScript

两款适配新版知乎网页版的油猴脚本，可单独安装，也可同时使用。支持知乎主站和知乎专栏。

## 安装

先安装 [Tampermonkey（篡改猴）](https://www.tampermonkey.net/)，再点击下表中的安装链接，在弹出的页面中确认安装或更新。

| 脚本 | 主要功能 | 远程安装 |
| --- | --- | --- |
| [知乎美化](./Zhihu-Beautification.user.js) | 自定义阅读宽度、暗黑模式、滚动时隐藏顶栏、限制图片高度 | [安装知乎美化](https://raw.githubusercontent.com/Linmiao010/ZhihuScript/master/Zhihu-Beautification.user.js) |
| [知乎增强](./Zhihu-Enhanced.user.js) | 快捷收起回答和评论、按用户或关键词过滤内容、置顶发布时间、直达问题 | [安装知乎增强](https://raw.githubusercontent.com/Linmiao010/ZhihuScript/master/Zhihu-Enhanced.user.js) |

安装链接指向本仓库 `master` 分支。若点击后只看到源码，复制安装链接到 Tampermonkey 的 **管理面板 → 实用工具 → 从 URL 安装**，每次安装一个脚本。已安装原版时，请避免同时启用同一脚本的两个版本。

## 使用

刷新已打开的知乎页面，点击浏览器工具栏中的 Tampermonkey 图标即可调整脚本设置。

- **知乎美化**　打开「宽屏显示」，勾选需要启用的页面并设置宽度，默认 1000 像素。修改宽度后刷新页面生效。
- **知乎增强**　在首页或问题页，左键点击正文两侧的空白处可收起当前回答或评论，右键点击可回到顶部。

## 来源与许可

基于 X.I.U 的 [XIU2/UserScript](https://github.com/XIU2/UserScript) 修改，沿用 [GPL-3.0](./LICENSE) 许可证。
