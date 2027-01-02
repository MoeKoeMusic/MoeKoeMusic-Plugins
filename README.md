# MoeKoeMusic Plugins

MoeKoeMusic 官方插件登记与索引仓库。

这个仓库不是插件源码仓库，而是 **插件市场登记仓库**，主要负责接收插件申请、保存审核通过后的快照信息，并维护客户端可读取的插件索引。

👉 [上架/更新插件](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/new?template=plugin_publish.yml)  | 🚫 [下架/举报插件](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/new?template=plugin_delist.yml)


## 仓库用途

这个仓库主要用于：

- 接收插件提交申请
- 接收下架插件申请（如下架、举报）
- 保存审核通过后的插件快照元数据
- 维护客户端可读取的插件索引文件 `plugins.json`
- 展示当前已登记插件列表

## 申请类型

当前仓库主要提供两类 Issue 入口：

- `上架插件`
  - 用于 **新上架插件**
  - 也用于 **更新已上架插件**
- `下架插件`
  - 用于 **申请下架插件**
  - 也用于 **举报插件存在安全、侵权、恶意行为或其他问题**

## 申请流程

### 上架插件

1. 通过 `上架插件` 模板创建 Issue
2. 选择 `操作类型`
   - `新上架`
   - `更新插件`
3. 填写仓库地址等信息
4. Action 自动进行基础校验
5. 维护者人工审核
6. 审核通过后使用 `Close as completed`
7. Action 自动生成 PR
8. PR 合并后，`plugins.json` 和 `README.md` 更新

### 下架插件

1. 通过 `下架插件` 模板创建 Issue
2. 选择处理类型
   - `申请下架`
   - `举报问题`
3. 填写目标插件信息和处理原因
4. Action 自动检查插件是否存在
5. 如果是 `申请下架`，还会校验当前提交用户是否为该插件作者
6. 维护者人工审核
7. 审核通过后使用 `Close as completed`
8. Action 自动生成 PR，并将插件状态改为 `delisted`

## 审核规则

### 上架插件的校验规则

- 必填字段必须完整
- `新上架` 时，插件 ID 不能已存在
- `更新插件` 时，插件 ID 必须已存在
- `更新插件` 必须由当前插件作者本人提交
- 插件仓库必须可公开访问
- 仓库中必须存在 `manifest.json`
- `manifest.json` 中必须包含合法的 `plugin_id`
- `manifest.json` 中必须包含插件名称 `name` 和插件描述 `description`，描述最多 100 个字符
- `manifest.json` 中的 `moekoe` 字段必须为 `true`
- 使用 `moekoe:nativeHost` 时，`manifest.json` 中的 `minversion` 必须大于或等于 `1.6.6`
- 审核只做元数据和静态信息检查，不执行第三方插件代码

### 下架插件的校验规则

- 目标插件必须存在于 `plugins.json`
- `申请下架` 必须由插件作者本人提交
- `举报问题` 不要求必须是插件作者

## 快照与版本规则

仓库保存的是 **审核通过时的插件快照信息**，而不是始终跟随源码仓库最新内容。

### 非编译型插件

- 审查时锁定默认分支当时的 commit
- `snapshotUrl` 保存固定到该 commit 的仓库页面链接
- `downloadUrl` 保存固定到该 commit 的仓库 zip 下载地址

### 编译型插件

- 审查时锁定当前审核版本对应的 `Release tag`
- `downloadUrl` 保存对应发行附件地址
- 最终写入 `plugins.json` 的 `downloadUrl` 与审查评论中的下载地址一致

## 数据说明

`plugins.json` 保存审核通过后的插件记录。

当前主要字段包括：

- `id`：插件唯一 ID
- `name`：插件名称
- `description`：插件描述
- `iconUrl`：插件图标地址
- `version`：当前已审核版本
- `status`：插件状态
- `author`：提交该插件申请的 GitHub 用户名
- `repositoryUrl`：插件源码仓库地址
- `downloadUrl`：当前审核通过版本的下载地址
- `buildRequired`：是否需要编译安装
- `networkAccess`：是否检测到网络访问能力
- `fileAccess`：是否检测到本地文件读写能力
- `binaryContent`：是否检测到可执行二进制或 Native Host 能力
- `storageAccess`：是否检测到存储权限
- `approvedAt`：审核通过时间
- `approvedIssueNumber`：对应审核 Issue 编号
- `approvedIssueUrl`：对应审核 Issue 地址
- `snapshot`：当前审核通过版本的快照信息

插件状态：

- `active`：正常上架 🟢
- `delisted`：已下架 🔴

## 申请注意事项

提交申请前，请注意以下内容：

- 不要提交私有仓库或无权限访问的仓库
- 仓库中必须包含有效的 `manifest.json`
- `manifest.json` 中的插件描述应清晰说明真实用途
- `manifest.json` 中需要声明 `moekoe: true`
- 使用 `moekoe:nativeHost` 的插件需要在 `manifest.json` 中声明 `minversion >= 1.6.6`
- 如果是 `更新插件`，请确认当前提交账号就是插件记录中的作者账号
- 如果插件需要编译安装，请确保对应审核版本已有可下载的发行产物
- 如果插件不需要编译安装，仓库应能直接对应到可审核的源码快照
- 请不要在申请中提供无法验证的下载地址或模糊版本描述
- 举报类申请请尽量提供清晰证据，便于维护者判断
- 插件Bug请前往原仓库反馈

## 审核结果说明

仓库中的自动化流程不会直接执行第三方插件代码。

审核结果通常分为两种：

- `check-passed`：自动校验通过，可进入人工审核
- `check-failed`：自动校验失败，需要补充信息或修正问题后重新提交

Issue 关闭方式含义如下：

- `Close as completed`：审核通过，自动生成 PR
- `Close as not planned`：审核不通过，不做数据变更

## [插件列表](https://music.moekoe.cn/plugins.html)

<!-- PLUGIN_LIST_START -->
| 图标 | ID | 名称 | 描述 | 版本 | 状态 | 作者 | 下载地址 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Cx330hug/playlist-sync/272a45b2bd27d6ab21830ef80e2e39ef5fedab3c/icons/icon16.png" alt="歌单同步" width="64" height="64"> | [playlist-sync](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/359) | [歌单同步](https://github.com/Cx330hug/playlist-sync) | 粘贴网易云音乐、QQ音乐歌单链接，或扫码登录网易云同步我的歌单；自动匹配酷狗曲库，在 MoeKoeMusic 里直接播放或加入队列。 | 1.0.3 | 🟢 | [Cx330hug](https://github.com/Cx330hug) | [下载](https://github.com/Cx330hug/playlist-sync/archive/272a45b2bd27d6ab21830ef80e2e39ef5fedab3c.zip) |
| <img src="https://raw.githubusercontent.com/aura-deak/MoeKoe-MPRIS-Lyrics/3d9c9877a46b0f831cb4405c2d79d360d7c370f7/icons/icon128.png" alt="MoeKoe MPRIS (Linux)" width="64" height="64"> | [moekoe-mpris](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/357) | [MoeKoe MPRIS (Linux)](https://github.com/aura-deak/MoeKoe-MPRIS-Lyrics) | 在 Linux 上注册 MPRIS2 D-Bus，新增歌词传输、接管播放控制 | 3.1.0 | 🟢 | [aura-deak](https://github.com/aura-deak) | [下载](https://github.com/aura-deak/MoeKoe-MPRIS-Lyrics/archive/3d9c9877a46b0f831cb4405c2d79d360d7c370f7.zip) |
| <img src="https://raw.githubusercontent.com/Lindon1102/moekoe-transparent-audio-fx/d2c93f69f8c15012803ed59e2afcbeba47d7bed2/icons/icon48.png" alt="MoeKoe 透明音效" width="64" height="64"> | [moekoe-transparent-audio-fx](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/354) | [MoeKoe 透明音效](https://github.com/Lindon1102/moekoe-transparent-audio-fx) | 10 段无损 EQ、空间立体声与轻量混响，实时切换，不降音量，无常驻失真。 | 1.0.0 | 🟢 | [Lindon1102](https://github.com/Lindon1102) | [下载](https://github.com/Lindon1102/moekoe-transparent-audio-fx/archive/d2c93f69f8c15012803ed59e2afcbeba47d7bed2.zip) |
| <img src="https://raw.githubusercontent.com/Yelastforbilibili/moekoe-dance-visuals/v0.1.1-alpha.1/public/icon.png" alt="舞动视觉" width="64" height="64"> | [wudong-visuals](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/351) | [舞动视觉](https://github.com/Yelastforbilibili/moekoe-dance-visuals) | 把 Mineradio 的 3D 歌词舞台与视觉控制台移植进 MoeKoe 全屏歌词页：13 种粒子预设、逐字擦除、节拍镜头、可调歌词外观。 | 0.1.1 | 🟢 | [Yelastforbilibili](https://github.com/Yelastforbilibili) | [下载](https://github.com/Yelastforbilibili/moekoe-dance-visuals/releases/download/v0.1.1-alpha.1/wudong-visuals-0.1.1-alpha.zip) |
| <img src="https://raw.githubusercontent.com/NightDreamCN/moekoe-blue_archive-theme/v0.6.0/public/assets/icon.png" alt="蔚蓝档案主题" width="64" height="64"> | [blue_archive-theme](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/348) | [蔚蓝档案主题](https://github.com/NightDreamCN/moekoe-blue_archive-theme) | The sky blue archive✨ | 0.6.0 | 🟢 | [LateDreamXD](https://github.com/LateDreamXD) | [下载](https://github.com/NightDreamCN/moekoe-blue_archive-theme/releases/download/v0.6.0/ba-theme-v0.6.0.zip) |
| <img src="https://raw.githubusercontent.com/gaozil996/MoeKoeMusic-LyricPanel/82a2e110b1bca39d60b5b5c2bc13dd54fc875ff5/icons/icon48.png" alt="歌词悬浮面板" width="64" height="64"> | [lyric-floating-panel](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/338) | [歌词悬浮面板](https://github.com/gaozil996/MoeKoeMusic-LyricPanel) | 全屏歌词页原样搬入完整播放栏；播放列表弹层正常显示，队列歌曲改为紧凑单行并把时长放在歌名后。 | 1.1.4 | 🟢 | [gaozil996](https://github.com/gaozil996) | [下载](https://github.com/gaozil996/MoeKoeMusic-LyricPanel/archive/82a2e110b1bca39d60b5b5c2bc13dd54fc875ff5.zip) |
| <img src="https://raw.githubusercontent.com/gaozil996/MoeKoeMusic-AudioSpectrum/9860beae6a426f2b8dad154c22b3aa92161a8766/icons/icon48.png" alt="音乐频谱" width="64" height="64"> | [audio-viz](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/337) | [音乐频谱](https://github.com/gaozil996/MoeKoeMusic-AudioSpectrum) | 全屏歌词页的真实音频频谱。WASAPI 环回、分频段多分辨率 FFT、打包立体声逐声道分析，64 个对数频段；设备按数据新鲜度选择，约 4ms 一帧。歌词设置面板支持屏幕内滚动。 | 1.5.1 | 🟢 | [gaozil996](https://github.com/gaozil996) | [下载](https://github.com/gaozil996/MoeKoeMusic-AudioSpectrum/archive/9860beae6a426f2b8dad154c22b3aa92161a8766.zip) |
| <img src="https://raw.githubusercontent.com/gaozil996/MoeKoeMusic-SonicScape/6ac0516753dec4fb905272d1fe7670a7e82f815f/icons/icon48.png" alt="声境音效 SonicScape" width="64" height="64"> | [sonic-scape](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/336) | [声境音效 SonicScape](https://github.com/gaozil996/MoeKoeMusic-SonicScape) | 全屏调音台：31 套预设、可拖点 10 段 EQ、三层动态低音、双段亮度、齿音保护、压缩、卷积混响、耳机 crossfeed、R128 响度、AutoEQ 导入。 | 1.1.1 | 🟢 | [gaozil996](https://github.com/gaozil996) | [下载](https://github.com/gaozil996/MoeKoeMusic-SonicScape/archive/6ac0516753dec4fb905272d1fe7670a7e82f815f.zip) |
| <img src="https://raw.githubusercontent.com/gaozil996/MoeKoeMusic-OfflineDownloader/06c5e2e543a760a1d374aa0579150683e8dab86b/icons/icon48.png" alt="离线下载器" width="64" height="64"> | [offline-downloader](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/340) | [离线下载器](https://github.com/gaozil996/MoeKoeMusic-OfflineDownloader) | 离线下载器，单曲与歌单批量下载，四档音质，直接写盘不弹保存框，保存目录可改。已适配 1.7.2+ 内置 API。 | 1.2.1 | 🟢 | [gaozil996](https://github.com/gaozil996) | [下载](https://github.com/gaozil996/MoeKoeMusic-OfflineDownloader/archive/06c5e2e543a760a1d374aa0579150683e8dab86b.zip) |
| <img src="https://raw.githubusercontent.com/gaozil996/MoeKoeMusic-WordLyric/af31ab9fa5dcc7e598f384428265ac5463674c36/icons/icon48.png" alt="逐字歌词" width="64" height="64"> | [word-by-word-lyric](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/342) | [逐字歌词](https://github.com/gaozil996/MoeKoeMusic-WordLyric) | 逐字歌词，一个字一个字跟着染色走进度，再读取酷狗同款 KRC 文件校准时间轴。可按 0.1 秒微调快慢，已适配 1.7.2+ 内置 API。 | 1.4.2 | 🟢 | [gaozil996](https://github.com/gaozil996) | [下载](https://github.com/gaozil996/MoeKoeMusic-WordLyric/archive/af31ab9fa5dcc7e598f384428265ac5463674c36.zip) |
| <img src="https://raw.githubusercontent.com/Yngu196/convenient-theme/0d9f32f40acdb48f7e0c6fe248edcfba765e0ed6/logo.png" alt="convenient主题" width="64" height="64"> | [convenient-theme](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/332) | [convenient主题](https://github.com/Yngu196/convenient-theme) | 仿 EchoMusic 、MoeKoeMusic Lite风格，附带简单的搜索建议功能 | 1.0.1 | 🟢 | [Yngu196](https://github.com/Yngu196) | [下载](https://github.com/Yngu196/convenient-theme/archive/0d9f32f40acdb48f7e0c6fe248edcfba765e0ed6.zip) |
| <img src="https://raw.githubusercontent.com/DarkEggman/moekoe-ai-playlist/f7f6b77da8d3970d9bb623c745028380b0070074/icons/icon128.png" alt="AI 临时歌单" width="64" height="64"> | [ai-playlist](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/328) | [AI 临时歌单](https://github.com/DarkEggman/moekoe-ai-playlist) | 输入一句话，AI 理解后按歌手搜歌，生成临时歌单：点任意一首单曲播放，或整单加入队列。不建账号歌单、不写收藏。需要自己填 OpenAI 兼容 API Key。 | 1.2.3 | 🟢 | [DarkEggman](https://github.com/DarkEggman) | [下载](https://github.com/DarkEggman/moekoe-ai-playlist/archive/f7f6b77da8d3970d9bb623c745028380b0070074.zip) |
| <img src="https://raw.githubusercontent.com/DarkEggman/moekoe-rec-proxy/v1.1.3/public/icons/icon128.png" alt="推荐增强代理" width="64" height="64"> | [moekoe-rec-proxy](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/329) | [推荐增强代理](https://github.com/DarkEggman/moekoe-rec-proxy) | 把「每日推荐」「私人好歌推荐」变得更懂你：按收藏和播放口味挑歌，每天换新。装好后点右侧「设置」，按 3 步开启（仅 Windows）。 | 1.1.3 | 🟢 | [DarkEggman](https://github.com/DarkEggman) | [下载](https://github.com/DarkEggman/moekoe-rec-proxy/releases/download/v1.1.3/moekoe-rec-proxy-1.1.3.zip) |
| <img src="https://raw.githubusercontent.com/LateDreamXD/moekoe-eq-reboot/7021f0ef18741f6a62b557b7cb2ee6bfb44d4661/icons/icon16.png" alt="31段均衡器音效插件" width="64" height="64"> | [moekoe-equalizer-reboot](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/322) | [31段均衡器音效插件](https://github.com/LateDreamXD/moekoe-eq-reboot) | 31段均衡器插件-为MoeKoeMusic提供音频处理-（首次安装-请点击托盘-MoeKoeMusic-再点击重启应用-重启完成之后即可正常使用） | 2.1.2 | 🟢 | [LateDreamXD](https://github.com/LateDreamXD) | [下载](https://github.com/LateDreamXD/moekoe-eq-reboot/archive/7021f0ef18741f6a62b557b7cb2ee6bfb44d4661.zip) |
| <img src="https://raw.githubusercontent.com/Cyxlover/moekoe-music-multi-playlist/v1.0.10/public/icon.png" alt="多播放列表" width="64" height="64"> | [moekoe-multi-playlist](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/319) | [多播放列表](https://github.com/Cyxlover/moekoe-music-multi-playlist) | 按播放器能力适配，保留五个播放列表并支持备份：右键添加到指定列表、浏览与点播、记住每个列表上次播放的歌曲。 | 1.0.10 | 🟢 | [Cyxlover](https://github.com/Cyxlover) | [下载](https://github.com/Cyxlover/moekoe-music-multi-playlist/releases/download/v1.0.10/moekoe-multi-playlist-1.0.10.zip) |
| <img src="https://raw.githubusercontent.com/Yngu196/TaskbarLyrics/v1.1.0/public/icons/icon256.png" alt="Windows任务栏歌词插件" width="64" height="64"> | [Taskbar-Lyrics](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/306) | [Windows任务栏歌词插件](https://github.com/Yngu196/TaskbarLyrics) | 在 Windows 任务栏上显示歌词，支持x64，原生arm64处于测试阶段 | 1.1.0 | 🟢 | [Yngu196](https://github.com/Yngu196) | [下载](https://github.com/Yngu196/TaskbarLyrics/releases/download/v1.1.0/moeKoe-taskbar-lyrics.zip) |
| <img src="https://raw.githubusercontent.com/oneday5799/AutoTeamVipForMoeKoe/b1ccf16b07491b88ab23ff5830666274c49ad6cf/icons/icon.png" alt="自动组队领VIP" width="64" height="64"> | [auto-team-vip](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/304) | [自动组队领VIP](https://github.com/oneday5799/AutoTeamVipForMoeKoe) | 自动参加概念版官方活动「组队瓜分酷狗概念版畅听VIP」并组队，插件入口在「音乐库」页面「组队领取 VIP」按钮右边。 | 1.2.1 | 🟢 | [oneday5799](https://github.com/oneday5799) | [下载](https://github.com/oneday5799/AutoTeamVipForMoeKoe/archive/b1ccf16b07491b88ab23ff5830666274c49ad6cf.zip) |
| <img src="https://raw.githubusercontent.com/fantexi444/moekoe-play-fullscreen/7e96dd95410c8f65dd39cbb29386419d61361786/icon128.png" alt="播放页全屏优化" width="64" height="64"> | [moekoe-play-fullscreen](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/300) | [播放页全屏优化](https://github.com/fantexi444/moekoe-play-fullscreen) | 播放页全屏优化：全屏按钮（全屏时点箭头回小窗）、全屏设置面板、960 高清封面、封面手势（点按播放暂停、左右滑切歌、上下滑切黑胶）、底部音量条、歌词背景过渡、沉浸式自动隐藏，适用 1.7.2 | 1.1.0 | 🟢 | [fantexi444](https://github.com/fantexi444) | [下载](https://github.com/fantexi444/moekoe-play-fullscreen/archive/7e96dd95410c8f65dd39cbb29386419d61361786.zip) |
| <img src="https://raw.githubusercontent.com/ncbldl0/moekoe-pixelbar-lyrics/cd2997e4c95cdc1da8bab0f8613f93aeaa399776/icons/icon16.png" alt="PixelBar 歌词" width="64" height="64"> | [moekoe-pixelbar-lyrics](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/296) | [PixelBar 歌词](https://github.com/ncbldl0/moekoe-pixelbar-lyrics) | 把 MoeKoe Music 的歌词实时推送到漫步者花再 Halo PixelBar 像素屏 | 1.5.1 | 🟢 | [ncbldl0](https://github.com/ncbldl0) | [下载](https://github.com/ncbldl0/moekoe-pixelbar-lyrics/archive/cd2997e4c95cdc1da8bab0f8613f93aeaa399776.zip) |
| <img src="https://raw.githubusercontent.com/3884634611-cloud/MoeKoeMusic-OfflineDownloader-Mac/3755fe9e7dc16d95954ca415ec2f036ca19a54d9/icons/icon48.png" alt="离线下载器（macOS / Windows）" width="64" height="64"> | [offline-downloader-mac](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/292) | [离线下载器（macOS / Windows）](https://github.com/3884634611-cloud/MoeKoeMusic-OfflineDownloader-Mac) | 离线下载器：单曲 + 歌单批量下载；四档音质；直接写盘不弹保存框，保存目录可在弹窗内改为任意磁盘（含外接盘 / U 盘）；本地程序起不来会自动检测并引导一键修复。 | 1.2.3 | 🟢 | [3884634611-cloud](https://github.com/3884634611-cloud) | [下载](https://github.com/3884634611-cloud/MoeKoeMusic-OfflineDownloader-Mac/archive/3755fe9e7dc16d95954ca415ec2f036ca19a54d9.zip) |
| <img src="https://raw.githubusercontent.com/AZLightXwX/MoeKoe-Music-SearchTips/1.4.0/public/icons/icon.png" alt="搜索建议" width="64" height="64"> | [com.moekoe.search-suggest](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/283) | [搜索建议](https://github.com/AZLightXwX/MoeKoe-Music-SearchTips) | 在搜索框中输入关键词时，实时显示搜索建议和热度 | 1.4.0 | 🟢 | [AZLightXwX](https://github.com/AZLightXwX) | [下载](https://github.com/AZLightXwX/MoeKoe-Music-SearchTips/releases/download/1.4.0/MoeKoe-Music-SearchTips-v1.4.0.zip) |
| <img src="https://raw.githubusercontent.com/tangtao-6/MoeKoeMusic-moekoe-heart-plugin/336d8f89a130f047b7792567570cc86eb1837776/icons/icon16.png" alt="MoeKoe 播放栏红心收藏" width="64" height="64"> | [moekoe-playerbar-heart](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/264) | [MoeKoe 播放栏红心收藏](https://github.com/tangtao-6/MoeKoeMusic-moekoe-heart-plugin) | 在播放栏和全屏歌词页点击红心即可添加或取消收藏，并实时高亮显示红心颜色 | 1.0.0 | 🔴 | [tangtao-6](https://github.com/tangtao-6) | [下载](https://github.com/tangtao-6/MoeKoeMusic-moekoe-heart-plugin/archive/336d8f89a130f047b7792567570cc86eb1837776.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/apple-music-theme/7d376cd04353b6eb804061e59e9d9121c80cce07/logo.png" alt="Apple Music 主题" width="64" height="64"> | [apple-music-theme](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/252) | [Apple Music 主题](https://github.com/MoeKoeMusic/apple-music-theme) | 将 MoeKoe Music 调整为 Apple Music 风格的侧边栏、毛玻璃内容区与悬浮播放器布局主题。 | 1.1.9 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/apple-music-theme/archive/7d376cd04353b6eb804061e59e9d9121c80cce07.zip) |
| <img src="https://raw.githubusercontent.com/chenyang137/MoeKoeMusic-artist-plugin/d2566378b82c96d13d47f19f5ad9d3e778ced425/icon-48.png" alt="歌手写真轮播" width="64" height="64"> | [artist-plugin](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/241) | [歌手写真轮播](https://github.com/chenyang137/MoeKoeMusic-artist-plugin) | 为播放器添加歌手写真轮播功能，在全屏歌词界面展示歌手写真背景图并自动轮播，支持右键菜单选择写真、保存写真与自定义轮播间隔 | 1.2.0 | 🟢 | [chenyang137](https://github.com/chenyang137) | [下载](https://github.com/chenyang137/MoeKoeMusic-artist-plugin/archive/d2566378b82c96d13d47f19f5ad9d3e778ced425.zip) |
| <img src="https://raw.githubusercontent.com/alksv1/moekoe-local-playlist-manager/3a32f8237b7118e5b8512d0345524fc170d68588/icons/icon16.png" alt="本地音乐歌单管理" width="64" height="64"> | [local-playlist-manager](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/232) | [本地音乐歌单管理](https://github.com/alksv1/moekoe-local-playlist-manager) | 将本地音乐添加到「我喜欢」和自建歌单，在当前客户端中与在线歌曲一起显示和播放。 | 1.0.4 | 🟢 | [alksv1](https://github.com/alksv1) | [下载](https://github.com/alksv1/moekoe-local-playlist-manager/archive/3a32f8237b7118e5b8512d0345524fc170d68588.zip) |
| <img src="https://raw.githubusercontent.com/xy-0233/Moekoeisland/1d5b1380d9bddf9016def8d711855efd7117a430/icons/icon48.png" alt="MoeKoeIsland 灵动岛" width="64" height="64"> | [moekoe-island](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/216) | [MoeKoeIsland 灵动岛](https://github.com/xy-0233/Moekoeisland) | MoeKoe Music 灵动岛 + 任务栏歌词组件（v1.7.24）。本版修复「灵动岛拖到屏幕右侧时右边直接陷进屏幕」——根因：锚定态（CFG['x'] 有值）胶囊贴窗口左缘、向右生长，而 v1.7.20 起换句动画期间窗口「只重绘、绝不动」（零抖动的结构性前提），于是岛停在屏幕右侧、下一句歌词更长时，胶囊右缘直接长出屏幕外且永不回夹（实测溢出 406px，上限约 600px = TEXT_W_MAX − 旧槽宽）。修法（v1.7.24「空帧预夹」）：在收缩→展开的交界帧（槽宽=0、透明度=0，屏幕上没有胶囊）按**目标宽度**把窗口一次性移到放得下的位置（`_reclamp_for_slot`），锚定态同步修正 CFG['x']；一次性移动发生在空帧上肉眼不可见，其后的展开窗口照旧纹丝不动 —— 右缘溢出清零且**不回退** v1.7.20 换句零抖动。顺带修复「松手弹一下」：CFG['x'] 写入后胶囊锚定从「窗口内居中」切到「贴左」，旧版 stay 落位走 200ms 动画会先左跳 (cw_win−cw)/2 再滑回（实测 231px）；现 stay 分支改瞬时 move + 同步 repaint，胶囊原地不动（snap_top 吸附顶栏仍走动画）。验收（probe_edge.py，anchor/drag 双场景 × 逐帧几何）：anchor 换句后最大溢出 0px（基线 406px）；drag 拖到右缘全程不出屏、松手 CFG['x'] == 胶囊左缘（误差 0.0px）、换句后溢出 0px、展开全程窗口 x 恒定。回归：verify_v1712_island 6/6、verify_v1718_island 13/13、edge_island 9/9、verify_v1716_scroll 11/11、verify_v1720_jitter 9/9、probe_pause 全 PASS、probe_songsync 6/6+6/6、probe_drag 6/6。回退：删去 `_advance_swap`/`_settle_swap`/`_apply_metrics` 三处 `_reclamp_for_slot` 调用并把 `_snap_now` stay 分支改回 `animate_to_target()` 即还原 v1.7.23 行为。 | 1.7.24 | 🟢 | [xy-0233](https://github.com/xy-0233) | [下载](https://github.com/xy-0233/Moekoeisland/archive/1d5b1380d9bddf9016def8d711855efd7117a430.zip) |
| <img src="https://raw.githubusercontent.com/silex030/MoeKoeMusic-Desktop-Lyrics-Controls/705f5cbb65f1a7ccef25c94643e5462425616fd2/icons/icon16.png" alt="桌面歌词悬浮控制" width="64" height="64"> | [desktop-lyrics-hover-controls](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/209) | [桌面歌词悬浮控制](https://github.com/silex030/MoeKoeMusic-Desktop-Lyrics-Controls) | 鼠标悬浮桌面歌词时显示上一曲、播放/暂停、下一曲和红心按钮，智能识别我喜欢收藏状态，点击红心收藏或取消收藏。 | 1.1.1 | 🟢 | [silex030](https://github.com/silex030) | [下载](https://github.com/silex030/MoeKoeMusic-Desktop-Lyrics-Controls/archive/705f5cbb65f1a7ccef25c94643e5462425616fd2.zip) |
| - | [moekoe-artist-albums](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/192) | [歌手专辑](https://github.com/shenzh21/moekoe-artist-albums) | 在 MoeKoe Music 歌手主页查看专辑，支持最新、热门排序与分页。 | 1.1.0 | 🟢 | [shenzh21](https://github.com/shenzh21) | [下载](https://github.com/shenzh21/moekoe-artist-albums/archive/c0425ab51fac44de6d6d171da96e64c416a9cdf7.zip) |
| - | [moekoe-hide-default-playlists](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/180) | [MoeKoe 隐藏默认歌单](https://github.com/jeffernn/moekoe-hide-default-playlists) | 隐藏音乐库与侧边栏中软件自带的的默认歌单及入口（我的云盘、本地音乐、创建歌单、我喜欢、默认收藏），支持隐藏筛选配置。 | 1.0.2 | 🟢 | [jeffernn](https://github.com/jeffernn) | [下载](https://github.com/jeffernn/moekoe-hide-default-playlists/archive/33732321996451a0d5eb07da5a5e05021f8b8e0b.zip) |
| <img src="https://raw.githubusercontent.com/z2oop/moekoe-theme-customizer/961a60b2043436c8885ee9d8e9554f5749b4a510/icons/icon.png" alt="MoeKoe Theme Customizer" width="64" height="64"> | [moekoe-theme-customizer](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/170) | [MoeKoe Theme Customizer](https://github.com/z2oop/moekoe-theme-customizer) | 个性化主题定制：自定义主色调 RGB、背景图与透明度、界面阴影增强 | 1.0.0 | 🟢 | [z2oop](https://github.com/z2oop) | [下载](https://github.com/z2oop/moekoe-theme-customizer/archive/961a60b2043436c8885ee9d8e9554f5749b4a510.zip) |
| <img src="https://raw.githubusercontent.com/z2oop/MoeKoeMusic_mod_lyspeed/b6b2f7dc2308b496a3c2d0ed3b6fb8d038df5f5e/icons/icon16.png" alt="MoeKoe 歌词同步调节" width="64" height="64"> | [moekoe-lyrics-sync](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/166) | [MoeKoe 歌词同步调节](https://github.com/z2oop/MoeKoeMusic_mod_lyspeed) | 实时调整歌词显示延迟，实现音画同步。正值让歌词延后，负值让歌词提前。 | 1.1.0 | 🟢 | [z2oop](https://github.com/z2oop) | [下载](https://github.com/z2oop/MoeKoeMusic_mod_lyspeed/archive/b6b2f7dc2308b496a3c2d0ed3b6fb8d038df5f5e.zip) |
| <img src="https://raw.githubusercontent.com/qiuyue123-star/moekoe-click-particle-effect/3959d28db72f25bf259ff7a837950f2a049084ad/icons/icon16.png" alt="全局鼠标点击特效" width="64" height="64"> | [moekoe-click-particle-effect](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/161) | [全局鼠标点击特效](https://github.com/qiuyue123-star/moekoe-click-particle-effect) | 为MoeKoeMusic提供全局鼠标点击粒子特效插件，支持渐变紫粒子、粉白蝴蝶结、水滴、不同颜色音符、小柑橘、水花、渐变橙粒子、小鱼干、糖果发卡、泡泡十种点击动画，可自由开关切换效果 | 1.1.3 | 🟢 | [qiuyue123-star](https://github.com/qiuyue123-star) | [下载](https://github.com/qiuyue123-star/moekoe-click-particle-effect/archive/3959d28db72f25bf259ff7a837950f2a049084ad.zip) |
| <img src="https://raw.githubusercontent.com/qiuyue123-star/global-video-bg-plugin/82aff6d348cea7e0292213442958ea0f20f35aa7/icons/icon16.png" alt="全局自定义动态背景" width="64" height="64"> | [global-video-bg-plugin](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/157) | [全局自定义动态背景](https://github.com/qiuyue123-star/global-video-bg-plugin) | 为MoeKoeMusic提供独立全局视频动态背景，无需其他背景插件打底，最大支持300MB视频永久存储，支持透明度调节，与其他背景类插件互斥不可同时运行，自带可拖动悬浮球沉浸式预览！(注：低配电脑可能用起来略微卡顿)！ | 1.1.3 | 🟢 | [qiuyue123-star](https://github.com/qiuyue123-star) | [下载](https://github.com/qiuyue123-star/global-video-bg-plugin/archive/82aff6d348cea7e0292213442958ea0f20f35aa7.zip) |
| - | [moekoe-smart-artist-search](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/154) | [MoeKoe Smart Artist Search](https://github.com/7832782/moekoe-smart-artist-search) | 点击歌手名时，自动按顿号分割多位歌手并弹出列表选择，解决联合搜索不精确的问题。 | 1.0.0 | 🟢 | [7832782](https://github.com/7832782) | [下载](https://github.com/7832782/moekoe-smart-artist-search/archive/7d4b12d5044b302d644eb256c9b895ceef2b7574.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/custom-app-background-plugin/3760b27c32856c1a14b39bec6086e0ffe717faff/icons/icon16.png" alt="自定义背景图" width="64" height="64"> | [custom-app-background](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/125) | [自定义背景图](https://github.com/MoeKoeMusic/custom-app-background-plugin) | 为MoeKoe Music提供自定义背景图能力，支持透明度调节。 | 1.0.1 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/custom-app-background-plugin/archive/3760b27c32856c1a14b39bec6086e0ffe717faff.zip) |
| <img src="https://raw.githubusercontent.com/LateDreamXD/moekoe-latelib/v0.1.0/public/icon.png" alt="LateLib" width="64" height="64"> | [late-lib](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/123) | [LateLib](https://github.com/LateDreamXD/moekoe-latelib) | LateDream's library for moekoe music plugins | 0.1.0 | 🟢 | [LateDreamXD](https://github.com/LateDreamXD) | [下载](https://github.com/LateDreamXD/moekoe-latelib/releases/download/v0.1.0/latelib-v0.1.0.zip) |
| <img src="https://raw.githubusercontent.com/RTuioi/MoeKoe-EQ-Plugin/d3e67d3ea8cc1add48d6081f86d913f2402ab3fb/icons/icon16.png" alt="31段均衡器音效插件" width="64" height="64"> | [moekoe-equalizer](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/120) | [31段均衡器音效插件](https://github.com/RTuioi/MoeKoe-EQ-Plugin) | 31段均衡器插件-为MoeKoeMusic提供音频处理-（首次安装-请点击托盘-MoeKoeMusic-再点击重启应用-重启完成之后即可正常使用） | 2.1.1 | 🔴 | [RTuioi](https://github.com/RTuioi) | [下载](https://github.com/RTuioi/MoeKoe-EQ-Plugin/archive/d3e67d3ea8cc1add48d6081f86d913f2402ab3fb.zip) |
| <img src="https://raw.githubusercontent.com/RTuioi/MoeKoeMusic-like-indicator-plugin/1547067e44e5cfc93648b778b1d7def23354b1ee/icons/icon16.png" alt="歌曲收藏状态指示器" width="64" height="64"> | [like-indicator-plugin](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/119) | [歌曲收藏状态指示器](https://github.com/RTuioi/MoeKoeMusic-like-indicator-plugin) | 为底部播放栏和全屏歌词界面,添加已收藏歌曲的,收藏红心状态反馈，让已收藏的歌曲红心状态不再是灰色。其他说明：刚搓出来只测试了,我的歌单、收藏歌单、首页推荐的歌单、搜索界面、排行榜、歌手页，私人推荐暂时无法测试。如使用插件出现问题，欢迎反馈，请说明是哪首歌曲且需带上日志。 | 1.0.0 | 🔴 | [RTuioi](https://github.com/RTuioi) | [下载](https://github.com/RTuioi/MoeKoeMusic-like-indicator-plugin/archive/1547067e44e5cfc93648b778b1d7def23354b1ee.zip) |
| <img src="https://raw.githubusercontent.com/BB-CHICKEN/Small-Audio-Info/ee130c7dec99dfc38739a4ea6fa05b9f5a996d06/icons.jpg" alt="MoeKoe Music 音乐信息显示插件" width="64" height="64"> | [Small-Audio-Info](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/114) | [MoeKoe Music 音乐信息显示插件](https://github.com/BB-CHICKEN/Small-Audio-Info) | 在播放器右侧显示当前歌曲的文件大小和音频采样率 | 1.5.0 | 🟢 | [BB-CHICKEN](https://github.com/BB-CHICKEN) | [下载](https://github.com/BB-CHICKEN/Small-Audio-Info/archive/ee130c7dec99dfc38739a4ea6fa05b9f5a996d06.zip) |
| <img src="https://raw.githubusercontent.com/BB-CHICKEN/MoeKoe-Music-Total-Play-Time/2e41d8cab09385b2e8650d012935938a86f097f1/icons.jpg" alt="MoeKoe Music 累计听歌时长插件" width="64" height="64"> | [Total-Play-time](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/113) | [MoeKoe Music 累计听歌时长插件](https://github.com/BB-CHICKEN/MoeKoe-Music-Total-Play-Time) | 在你的个人主页右下角显示累计听歌时长 | 2.3.0 | 🟢 | [BB-CHICKEN](https://github.com/BB-CHICKEN) | [下载](https://github.com/BB-CHICKEN/MoeKoe-Music-Total-Play-Time/archive/2e41d8cab09385b2e8650d012935938a86f097f1.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/moekoe-comments-panel/aef8c14d81163fc7370177e58abea8d09317ff4f/icons/icon128.png" alt="MoeKoe 评论面板" width="64" height="64"> | [moekoe-comments-panel](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/109) | [MoeKoe 评论面板](https://github.com/MoeKoeMusic/moekoe-comments-panel) | 为 MoeKoe Music 增加歌单/专辑评论区。 | 1.1.0 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/moekoe-comments-panel/archive/aef8c14d81163fc7370177e58abea8d09317ff4f.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/moekoe-desktop-carousel/d8cdeda8ed8b9290c50697f78f95006c5731882b/icons/icon128.png" alt="MoeKoe 桌面封面轮播" width="64" height="64"> | [moekoe-desktop-carousel](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/107) | [MoeKoe 桌面封面轮播](https://github.com/MoeKoeMusic/moekoe-desktop-carousel) | 一个 MoeKoe Music Windows桌面封面轮播插件。 | 1.0.1 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/moekoe-desktop-carousel/archive/d8cdeda8ed8b9290c50697f78f95006c5731882b.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/moekoe-lyric-desktop/f4b755b034e3797efa901d3e459909a6093b918b/icons/icon128.png" alt="MoeKoe 桌面歌词(Windows)" width="64" height="64"> | [moekoe-lyric-desktop](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/92) | [MoeKoe 桌面歌词(Windows)](https://github.com/MoeKoeMusic/moekoe-lyric-desktop) | 一个MoeKoe Music的Windows第三方桌面歌词程序插件. | 1.0.0 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/moekoe-lyric-desktop/archive/f4b755b034e3797efa901d3e459909a6093b918b.zip) |
| <img src="https://raw.githubusercontent.com/RTuioi/MoeKoeMusic-audio-effect-plugin/526f2aac7912d18242446d2e19f3ae03cd74f122/icon-48.png" alt="在线音效插件" width="64" height="64"> | [audio-effect-plugin](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/73) | [在线音效插件](https://github.com/RTuioi/MoeKoeMusic-audio-effect-plugin) | 为播放器添加在线音效功能-音效- \|钢琴 \| 乐器 \| 尤克里里 \| 唢呐 \| DJ \| 伴奏 \| - 其他设置-高潮模式（只播放原曲高潮部分） | 1.0.2 | 🟢 | [RTuioi](https://github.com/RTuioi) | [下载](https://github.com/RTuioi/MoeKoeMusic-audio-effect-plugin/archive/526f2aac7912d18242446d2e19f3ae03cd74f122.zip) |
| <img src="https://raw.githubusercontent.com/MoeKoeMusic/custom-background/b33565501f855b56bcb2b8dba034e6eaa4bda3d5/icons/icon16.png" alt="MoeKoe自定义背景插件V2" width="64" height="64"> | [custom-background](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/56) | [MoeKoe自定义背景插件V2](https://github.com/MoeKoeMusic/custom-background) | 为 MoeKoe Music自定义个人主页背景和歌单封面插件。 | 2.0.0 | 🟢 | [iAJue](https://github.com/iAJue) | [下载](https://github.com/MoeKoeMusic/custom-background/archive/b33565501f855b56bcb2b8dba034e6eaa4bda3d5.zip) |
| <img src="https://raw.githubusercontent.com/Elysium1314/MoeKoe-Music-Disable-Single-Song-Display/5bbb8996f468dbff3593e36d19e6593b012274f7/icons.jpg" alt="阻止“我喜欢听”下出现神秘单曲" width="64" height="64"> | [disable-single-song-display](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/39) | [阻止“我喜欢听”下出现神秘单曲](https://github.com/Elysium1314/MoeKoe-Music-Disable-Single-Song-Display) | 阻止“我喜欢听”下出现奇奇怪怪的单曲，如果你不想看见它们的话，试试这个吧！ | 1.0.0 | 🟢 | [Elysium1314](https://github.com/Elysium1314) | [下载](https://github.com/Elysium1314/MoeKoe-Music-Disable-Single-Song-Display/archive/5bbb8996f468dbff3593e36d19e6593b012274f7.zip) |
| <img src="https://raw.githubusercontent.com/zc217888/moekoe-lyrics-extractor/6d515519e481408673651605827a22ed2f93469e/icons/icon16.svg" alt="歌词提取器" width="64" height="64"> | [moekoe-lyrics-extractor](https://github.com/MoeKoeMusic/MoeKoeMusic-Plugins/issues/33) | [歌词提取器](https://github.com/zc217888/moekoe-lyrics-extractor) | 提取当前播放歌曲的歌词并保存为 TXT 文件，支持翻译歌词和时间戳 | 1.0.0 | 🟢 | [zc217888](https://github.com/zc217888) | [下载](https://github.com/zc217888/moekoe-lyrics-extractor/archive/6d515519e481408673651605827a22ed2f93469e.zip) |
<!-- PLUGIN_LIST_END -->
