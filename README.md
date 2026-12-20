# New Music 现代音乐播放器（weiruan-New-Music）

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-New-Music)](https://github.com/weiruankeji2025/weiruan-New-Music/stargazers) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-weiruan.org-blue.svg)](https://weiruan.org)

> **三个音乐项目的区别**：本仓库是 **Next.js 全栈版**，扫描本地音乐文件夹建库、SQLite 存数据，适合自托管一台音乐服务器；[weiruan-music](https://github.com/weiruankeji2025/weiruan-music) 是**云盘存储版**，音乐放在云盘里；[weiruan-music-player](https://github.com/weiruankeji2025/weiruan-music-player) 是**纯前端版**，无需后端、打开即用。本地曲库自托管选本仓库。

一款功能丰富的现代音乐播放器（类似音流 Stream Music），基于 Next.js 全栈开发：本地音乐库、歌单、同步歌词一应俱全。

## 功能亮点

- **音乐库管理**：自动递归扫描本地音乐文件夹，解析元数据（标题/艺术家/专辑/封面），支持 MP3、FLAC、WAV、OGG、M4A、AAC、WMA、OPUS、AIFF、APE，按歌曲/专辑/艺术家/流派浏览，带库统计
- **播放功能**：完整播放控制、HTTP Range 流式传输支持拖拽进度、顺序/列表循环/单曲循环/随机播放、播放队列管理（添加/移除/拖拽排序）、音量控制
- **播放列表**：创建/编辑/删除自定义歌单、曲目排序、智能歌单（规则自动筛选）、歌单封面
- **歌词**：LRC 时间轴解析与同步高亮、纯文本歌词、翻译支持、点击歌词跳转、自动滚动
- **搜索与收藏**：全局搜索（歌曲/专辑/艺术家/歌单）实时防抖分类展示，歌曲收藏、播放历史
- **界面**：深色/浅色主题、响应式布局、可折叠侧边栏、全屏正在播放页、列表/网格视图切换

**技术栈**：Next.js 14（App Router）+ TypeScript + Tailwind CSS + Zustand，数据库 SQLite + Prisma，音频解析 music-metadata，图片处理 Sharp。API 覆盖歌曲/专辑/艺术家/歌单/搜索/收藏/历史/队列/音乐库/设置，详见原 README 接口表与仓库源码。

## 安装 / 使用

```bash
git clone https://github.com/weiruankeji2025/weiruan-New-Music.git
cd weiruan-New-Music
npm install
npx prisma db push
npm run dev
```

打开 http://localhost:3000 访问应用。更详细的安装说明见仓库内 `INSTALL.md`，环境变量参考 `.env.example`。

## 相关项目

- [威软科技工具集](https://weiruan.org/index.php/tools/) — 更多威软开源工具
- [weiruan-music（云盘存储版）](https://github.com/weiruankeji2025/weiruan-music) — 音乐存云盘的播放器
- [weiruan-music-player（纯前端版）](https://github.com/weiruankeji2025/weiruan-music-player) — 无需后端的纯前端播放器

## License

[MIT](LICENSE) © 2026 weiruankeji2025
