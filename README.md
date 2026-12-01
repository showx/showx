# shengsheng（showx）· 开源工具目录

从 2012 年写 PHP 框架和 Linux 部署脚本开始，我一直把自己反复遇到的问题做成小工具。这里也收录了我用 Go 和 Rust 做的桌面应用，以及本地 AI、游戏和硬件实验。

[桌面与文件](#桌面与文件) · [开发与部署](#开发与部署) · [监控与数据](#监控与数据) · [AI 与媒体](#ai-与媒体) · [邮件与协作](#邮件与协作) · [框架与学习](#框架与学习) · [游戏与硬件](#游戏与硬件)

按 `Ctrl + F`（Mac 用 `⌘ + F`）可以直接搜用途或平台，例如「截图」「定时任务」「Windows」。更多项目见 [GitHub 全部仓库](https://github.com/showx?tab=repositories)。

**2026-12-01 更新**　[批量抠图 · CutOutShow](https://github.com/showx/CutOutShow) · [部署服务 · jenshow](https://github.com/showx/jenshow) · [自建邮箱 · mailshow](https://github.com/showx/mailshow)

## 桌面与文件

| 想做什么 | 项目 | 使用环境 |
| --- | --- | --- |
| 把截图置顶，对照其他窗口工作 | [ScreenshotPaper](https://github.com/showx/ScreenshotPaper) | macOS |
| 找出哪些文件和目录占用磁盘最多 | [diskshow](https://github.com/showx/diskshow) | 终端 |
| 比较本地和远端目录，逐行查看文本差异 | [compareshow](https://github.com/showx/compareshow) | Windows、macOS、Linux，支持 SFTP |
| 把 PDF 按页转成图片，或把图片压缩到指定大小 | [pdf2img](https://github.com/showx/pdf2img) | Windows 64 位 |
| 用加密密码库保存账号密码和文档链接 | [passwordli](https://github.com/showx/passwordli) | 本地桌面应用 |
| 写 Markdown 博客，预览并发布到 GitHub Pages | [blogshow](https://github.com/showx/blogshow) | 桌面编辑器 |

## 开发与部署

| 想做什么 | 项目 | 使用环境 |
| --- | --- | --- |
| 一键启动项目的前端和后端，在同一窗口看日志 | [RunWeb](https://github.com/showx/RunWeb) | Windows |
| 从系统托盘启停本地 Rust、Go 服务并查看日志 | [RustTool](https://github.com/showx/RustTool) | macOS（Apple Silicon） |
| 查看 Git 差异、暂存改动、提交或切换分支 | [gitshow](https://github.com/showx/gitshow) | Windows |
| 配置服务器环境，发布前端和后端 | [jenshow](https://github.com/showx/jenshow) | Linux |
| 在服务器之间传送、导入和导出 Docker 镜像 | [dockershow](https://github.com/showx/dockershow) | Linux、Docker |
| 搭建 LNMP 环境，在不同 PHP 版本之间切换 | [valilnmp](https://github.com/showx/valilnmp) | Ubuntu、CentOS |
| 配置精确到秒的定时任务 | [cronshow](https://github.com/showx/cronshow) | Linux、PHP |

## 监控与数据

| 想做什么 | 项目 | 使用环境 |
| --- | --- | --- |
| 在终端或悬浮窗监控系统，查看网速和进程 | [tipshow](https://github.com/showx/tipshow) | Linux、macOS |
| 抓包调试电脑或手机的 HTTP、HTTPS 请求 | [TcpShow](https://github.com/showx/TcpShow) | 桌面代理 |
| 按域名或 IP 规则分流本地代理流量 | [ClashShow](https://github.com/showx/ClashShow) | 命令行，支持 Clash 配置子集 |
| 审计终端上的进程、文件、USB 和网络事件 | [GuardShow](https://github.com/showx/GuardShow) | Windows |
| 检查 MySQL 连接和认证，分析 InnoDB 缓冲池 | [mysqlshow](https://github.com/showx/mysqlshow) | 命令行 |
| 搜索和编辑 Redis 键值，切换数据库 | [redisshow](https://github.com/showx/redisshow) | 终端 |
| 浏览 Kafka 主题、分区、消息和消费者组 | [kafkashow](https://github.com/showx/kafkashow) | 终端 |

## AI 与媒体

| 想做什么 | 项目 | 使用环境 |
| --- | --- | --- |
| 给商品图或人像抠图，导出透明 PNG，放大图片 | [CutOutShow](https://github.com/showx/CutOutShow) | Windows、Linux，本地网页 |
| 用 OCR 识别表格截图，导出 Excel、CSV 或 JSON | [ocrshow](https://github.com/showx/ocrshow) | Windows、Linux，网页或命令行 |
| 用同一段参考声音比较克隆模型，做盲听评分 | [VoiceShow](https://github.com/showx/VoiceShow) | Apple Silicon，macOS 26+ |
| 根据文字生成图片、视频，或用首尾帧生成视频 | [aishow](https://github.com/showx/aishow) | 本地网页，MiniMax-H3 |
| 向 Obsidian 笔记提问，按引用找回原文 | [RagShow](https://github.com/showx/RagShow) | 本地 RAG 检索 |
| 从一个入口给多台电脑上的 AI Agent 分派任务 | [agentshow](https://github.com/showx/agentshow) | 网页、企业微信 |

## 邮件与协作

| 想做什么 | 项目 | 使用环境 |
| --- | --- | --- |
| 给自己的域名搭邮箱，让团队共用业务地址收发邮件 | [mailshow](https://github.com/showx/mailshow) | Linux，可用 Docker 部署 |
| 汇总飞书日程、待办和文档，生成会议纪要 | [FeishuShow](https://github.com/showx/FeishuShow) | 飞书、本地网页 |
| 把 Prometheus 告警和 GitLab 通知推送给值班人 | [WorkWeiXinShow](https://github.com/showx/WorkWeiXinShow) | 企业微信、自托管 |
| 管理个人微信会话，定时发送消息 | [WeixinClawBot](https://github.com/showx/WeixinClawBot) | Windows |
| 把屏幕上可见的朋友圈整理成本地时间线 | [MomentShow](https://github.com/showx/MomentShow) | macOS、微信 4 |
| 用看板跟进需求、任务和缺陷，安排迭代 | [todoshow](https://github.com/showx/todoshow) | 自托管网页 |

## 框架与学习

| 想做什么 | 项目 | 技术或资料 |
| --- | --- | --- |
| 用轻量框架搭建 PHP Web 应用 | [phpshow](https://github.com/showx/phpshow) | PHP、Workerman |
| 给小型 HTTP 服务添加路由与中间件 | [SilangPHP](https://github.com/showx/SilangPHP) | PHP |
| 参考已有目录结构组织 Go 项目 | [SilangGo](https://github.com/showx/SilangGo) | Go |
| 查看 Gin 服务的请求指标并做性能分析 | [ginshow](https://github.com/showx/ginshow) | Go、Gin、pprof |
| 在同一后台管理多个域名的网站内容 | [anywaycms](https://github.com/showx/anywaycms) | Go、Vue |
| 跟着示例学习文本和视频模型的 LoRA 微调 | [LoraShow](https://github.com/showx/LoraShow) | 教程、训练脚本 |
| 按主题找计算机书籍 | [book](https://github.com/showx/book) | Linux、网络、算法、数据库等 |

## 游戏与硬件

| 想做什么 | 项目 | 平台或设备 |
| --- | --- | --- |
| 在 Kindle 上玩 Game Boy 游戏，使用触控和即时存档 | [kindleboy](https://github.com/showx/kindleboy) | Kindle KT3，基于 [KindleBoy](https://github.com/itsParassharma/KindleBoy) |
| 跟着工作坊用 AI 修改一个能玩的 2D 小游戏 | [gameshow](https://github.com/showx/gameshow) | Godot 4、Cursor |
| 训练两个智能体对战《拳皇 97》 | [AiKof97](https://github.com/showx/AiKof97) | MAME、PPO |
| 用固定随机种子复现一手德州扑克，调试发牌与结算规则 | [PokerShow](https://github.com/showx/PokerShow) | 浏览器或命令行 |
| 让云台跟随画面中的人物 | [PocketShow](https://github.com/showx/PocketShow) | DJI Osmo Pocket 3 |
| 利用 Wi-Fi 信道变化感知房间里的人数 | [espshow](https://github.com/showx/espshow) | ESP32-S3、2.4 GHz Wi-Fi |

<details>
<summary>查看项目截图：RunWeb、tipshow、kindleboy</summary>

| RunWeb · 服务启动器 | tipshow · 系统监控 |
| --- | --- |
| [![RunWeb 的服务与日志窗口](https://raw.githubusercontent.com/showx/RunWeb/master/docs/screenshots/overview.png)](https://github.com/showx/RunWeb) | [![tipshow 系统监控悬浮窗](https://raw.githubusercontent.com/showx/tipshow/master/docs/screenshots/overview.png)](https://github.com/showx/tipshow) |

[![kindleboy 的游戏列表、游戏画面和暂停菜单](https://raw.githubusercontent.com/showx/kindleboy/master/docs/images/gameboy-ui.png)](https://github.com/showx/kindleboy)

</details>
