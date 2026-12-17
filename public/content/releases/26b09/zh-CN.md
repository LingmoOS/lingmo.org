# Lingmo OS 5.0 26b09（Lithium）

**发布日期：** 2026 年 12 月 17 日

本批次是 26b08 之后的一次大范围更新：新增四个原生应用、SDK 的液态玻璃与弹簧动效体系、合成器的 Stage Manager 首个实现，以及让 ISO 得以正常产出的构建链路修复。

### 新功能

- 新增原生照片应用 `lingmo-photos`：SQLite 图片索引与后台目录扫描、按拍摄日期分组的时间线、相册与成员关系、导入、收藏与最近删除；查看器支持缩放、翻转、全屏、幻灯片与前后切换，编辑模式提供亮度、对比度、饱和度和色温滑杆及旋转、重置和另存副本，原图不被覆盖。
- 新增字体查看器 `lingmo-font-viewer`：以字体本身渲染预览，支持安装与移除、安装状态显示、单实例、桌面 MIME 关联与双击打开；安装前校验字体并原子写入，同名不同字体自动换名。
- 新增原生 Debian 软件包安装器 `lingmo-package-installer`：支持本地 `.deb` 拖放与确认安装，通过 PackageKit D-Bus 交互事务读取真实进度、错误与完成状态，并允许 PolicyKit 弹出图形授权对话框。
- `lingmo-music-player` 界面全面重设计：六页侧栏导航（正在播放、音乐库、播放列表、本地文件、设置、全屏歌词）、本地音乐库管理与文件导入、专辑封面与 `.lrc`/内嵌歌词、播放队列与随机/单曲/列表循环、迷你播放条，主题跟随系统并支持应用内浅色/深色覆盖。
- `lingmo-appstore` 按参考商店重做界面：侧栏七个一级入口（探索、创作、工作、游戏、开发、类别、已安装），新增探索页、类别页、分区页、搜索结果页、应用详情页与已安装页；引入来源标记体系与官方 > Flatpak > Debian 的来源优先级。
- `lingmo-clock` 改为无侧栏的四页时钟（世界时钟／闹钟／秒表／计时器）：世界时钟用 Natural Earth 陆地轮廓绘制明暗地图并绘制晨昏线，城市按经纬度落点、可搜索添加与拖动排序；闹钟改为卡片网格，秒表支持数字/模拟表盘与分段标色。
- `lingmo-compositor` 交付 Stage Manager 首个实现切片：独立于虚拟桌面的 StageGroup、按 Desk 隔离的组选择、窗口可见性与焦点协调、每输出组归属、可滚动 Aurora 侧栏与受控窗口快照；组切换保留窗口几何。
- `lingmo-compositor` 与 `lingmo-sdk` 新增 `ext-background-effect-v1` 协议与 LookPack 基础，客户端可请求模糊其表面某一区域背后的内容，控制中心的玻璃与圆角跟随当前 LookPack。
- `lingmo-sdk` 新增共享侧栏控件 `SidebarList` / `SidebarItem`，统一导航条目的图标、选中、悬停、按下、焦点与键盘操作，并提供通用右键菜单回调。
- `lingmo-sdk` 新增 `ui/motion.h`：控件动效统一为可中断弹簧（阻尼 + 刚度），按帧间隔积分；控件不再各自写死时长与曲线。
- `lingmo-sdk` 实现控件级液态玻璃：窗口每帧先绘制不含玻璃控件的 Backdrop，玻璃控件取自身区域模糊或折射后铺进形状，按钮与下拉触发器共用同一材质实现。
- `lingmo-compositor` 完善启动台文件夹：根据成员共有的桌面分类自动生成本地化名称并迁移旧的默认名称，支持文件夹内拖动排序、拖出应用与仅剩单个应用时自动解散。
- 账户创建从安装期移到初始设置：`lingmo-initial-setup` 在首次设置中创建账户，`lingmo-installer` 移除安装期用户创建。
- `lingmo-installer-config` 重做安装类型与品牌界面：只保留并默认选中“常规安装”，右侧显示新的 Lingmo 桌面预览图，样式对齐 SDK 的颜色、圆角、按钮、输入框、列表与进度条。
- 新增独立的 `scripts/immutable/` 构建流水线（Phase 1），产出带 `/install/` 载荷的不可变镜像与 VM PoC；默认 Live 流水线、配置与产物命名保持不变。
- `lingmo-filemanager` 的“此电脑”支持文件夹与磁盘双击打开、统一右键菜单、属性查看及可移动设备弹出，弹出成功后通过系统通知提示安全移除。
- `lingmo-sdk` 的后退/前进改为共享 `NavigationButtons` 控件（一块板 + 1px 发丝线），文件管理器、文件选择器与设置窗口统一复用。
- `lingmo-sdk` 全局状态栏菜单弹出项显示应用提供的主题图标与快捷键，没有快捷键的项目不再显示占位。

### 更新

- 执行工作区统一版本轮转（PATCH 18 触发）：除 `lingmo-sdk` 外所有包 MINOR +1、PATCH 归零，各仓库同步 `debian/changelog` 与版本事实来源；`lingmo-sdk` 保持 `5.5.1+lingmo5u1`。
- 桌面元包 `lingmo-meta` 新增依赖 `lingmo-reminders` 与 `lingmo-graphics`，安装完整桌面时一并安装提醒事项应用与 CSS 主题引擎运行库。
- `lingmo-package-installer` 桌面入口与关于对话框改用图标主题中的 `lingmo-debinstaller`，不再安装自绘图标；新增 OBS 上传工作流。
- 工作区规范明确：所有桌面应用必须接入全局应用菜单且包含“帮助 → 关于<应用名>”；第一类应用必须使用 `SidebarList` / `SidebarItem` 绘制侧栏导航；每次提交必须写入根 `CHANGELOGS`，并规定 PATCH 上限与多语言发布流程。
- 补齐多仓库翻译完整性与 `lingmo-compositor` 多语言目录；修正指针加速曲线的许可证声明。
- `lingmo-sdk` 调整 Classic 模式按钮背景与边框颜色，修复 `HeaderButton` 悬停动画的启动方式。

### 优化

- `lingmo-sdk` 将控件级玻璃收成一处 `paintGlassSurface()`：Backdrop 取样与模糊、薄幕、形状之外的阴影、有方向的光边及无离屏表面时的实色回退只此一份；按钮与下拉触发器只通过 `GlassSurfaceState` 表达差异。
- 玻璃材质细节统一：边光改为整圈闭合路径上的纵向渐变，底边不再是一道白线；下拉触发器去掉内侧暗轮廓；标签栏改为真正的凹槽与带真实阴影的选中片；文本框与搜索框改为单层平填充、不描边不做渐变。
- 抬升板统一到法线驱动的 rim，`strokeLitRim()` 移除；玻璃按钮的涟漪改为平铺状态层 + 触点脉冲，不再出现横贯按钮的灰带。
- `lingmo-aurora` 外壳动效收上控件那套弹簧数值，替换此前散落在状态栏、Dock、工作台、控制中心与登录界面里的五套节奏。
- `lingmo-compositor` 高效任务栏尺寸与状态区细节：应用图标随任务栏高度缩放、启动器使用独立圆形按钮、托盘间距收紧、电池图标恢复 22:16 比例、控制中心电源图标缩为紧凑圆形按钮，并新增相应回归测试。
- `lingmo-settings` 外观页与桌面/程序坞页的预览按图片比例铺满并裁切，强调色外环与内部填充统一为圆形，控件风格补上经典与液态玻璃两张预览图。
- `lingmo-clock` 统一世界时钟城市、数字时间与操作按钮列，长城市名按列宽省略，移除标题栏本地三点菜单并接入全局菜单。
- `lingmo-photos` 查看器标题栏工具布局与主页快捷入口重排，图标工具带改用 SDK `RoundImageButton`，操作统一经全局菜单提供。

### 修复

- 修复 `lingmo-initial-setup` 完成页账户创建卡住：已发布的 1.5.0 包要求 systemd 执行 `/usr/libexec/lingmo-initial-setup/finalize`，实际却安装为 `lingmo-initial-setup-finalize`；现快进发布路径修复，并显式声明 `udev` 构建依赖以解开 Debian Testing 的 `unresolvable`。
- 修复首次设置会话黑屏：会话现通过 `lingmo-wayland-session` 启动合成器、会话服务与桌面，初始设置应用由 XDG 自启动全屏显示，完成后注销该会话。
- 修复 ISO 构建链路：`tools/ci/download-broadcom.sh` 从失效的 `-32` 更新到 `-33` 并同步 SHA-256；`lingmo-hacks.chroot` 钩子改为重新安装 `lingmo-base-files` 并从 `/usr/lib/os-release` 读取 `BUILD_ID`，绕开包安装阶段可能被替换的 `/etc/os-release`。
- 修复 `lingmo-sdk` 中 Flatpak 应用进不了菜单：`paths::dataDirectories()` 此前从不读 `XDG_DATA_DIRS`，现正确纳入会话额外数据目录，Flatpak 导出的条目、hicolor 图标与 MIME 类型可被扫描。
- 修复 `lingmo-settings` 搜索框下方的白色亮带：侧栏顶部渐隐层强度现跟随列表被裁切的量，静止在顶部时为 0。
- 修复 Liquid Glass 按钮的洋红色背景（补齐缺失的中性半透明背景配方）并增加渲染回归测试。
- 修复启动台文件夹黑色背景与退出后的图标恢复：打开前抓取并模糊启动台当前画面作为卡片底图，按 desktop ID 启动成员。
- `lingmo-appstore` 修复安装按钮反映已装状态、来源优先级、首页卡片可点击、刷新图标字形与 SDK 圆角同心；安装进度改为按钮下方同宽进度条，配合暂停/继续与取消、跨页面状态保留及安装成功提示。
- `lingmo-photos` 修复横竖屏编辑预览比例、翻转未写入导出副本、玻璃侧栏工作区半透明、标题栏侵入窗口控制区域及数据库跨线程访问。
- `lingmo-package-installer` 修复底部操作按钮重叠、重复应用菜单名称、拖入软件包与左右卡片样式不一致。
- `lingmo-installer` 修复首次启动网络权限：`networkcfg` 删除复制连接中的 `permissions=` 用户限制，避免首次创建的真实账户无权使用已保存网络。
- `lingmo-compositor` 修复关闭启动台文件夹后的图标恢复与应用启动；`lingmo-filemanager` 修复此电脑目录与磁盘卡片的指针事件及属性对话框高度。
- 修复 `lingmo-sdk` 玻璃按钮涟漪灰带、经典控件悬停动画与多仓库翻译缺项。

### 发行范围与下载

本发行注记覆盖 26b09 批次中已发布的软件包变更。镜像为 `lingmoOS-5.0-unstable-26b09-desktop-amd64.iso`，大小 3.06 GiB（3.29 GB），SHA-256 为 `f4185306101cc89da24328050aa3d3a35f6ec03a72157006b67243f8adf87494`。

ISO 通过 [OneDrive](https://1drv.ms/f/c/66ff153d0c4582c9/IgCnxZNhEffjS5VTUh-r8lixAcOKnjtpejcoTTHDryUIVQw?e=xj3wXR) 与 [Google Drive](https://drive.google.com/drive/folders/1DM5m9BISfVXHwtkzs94XK4ff1FujQaUA?usp=drive_link) 两个网盘文件夹发布，请在文件夹中选择上述 ISO 与 `sha256sum.txt`，下载后用 `sha256sum --check --ignore-missing sha256sum.txt` 校验。Stage Manager、LookPack 与不可变镜像流水线的真机、多显示器与 GPU 验收仍在进行；其余未单独说明的功能按各组件回归测试覆盖。
