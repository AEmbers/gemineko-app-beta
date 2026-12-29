# Changelog
## [0.9.9] - 2026-12-29

配套桌面端 **Gemineko Hive `v1.2.21+`**：

### Added & Fixed
- 待补充本公测版本核心变更与修复项。

## [0.9.8] - 2026-12-28

配套桌面端 **Gemineko Hive `v1.2.21+`**：

### Added & Fixed
- 待补充本公测版本核心变更与修复项。

## [0.9.7] - 2026-12-28

配套桌面端 **Gemineko Hive `v1.2.20+`**：

### Added & Fixed
- 适配 Antigravity 2.41~2.43.1（Helium 第 6 角色、双 Orchestrator、XHigh、PRoot agy 1.6.5），报错默认折叠防溢出、切换大会话 LRU 热缓存秒开、胶囊预测升级多轮 14 场景与历史语境召回，并包含 ACP 取消卡死修复。

## [0.9.4] - 2026-12-13

- 修复本机 PRoot 发图/执行时 `stderr` 输出超过 64 KiB 管道缓冲区导致的假死：改为后台异步分块排空并保留 `<= 8 KiB` UTF-8 安全尾部诊断信息，同时绑定挂载 `cacheDir/attachments` 至容器内路径，防止无挂载裸路径静默失败。
- 为 ACP `session/prompt` 增加流式活性/空闲超时（默认 120s，收到流式事件或待用户审批时自动续期）与 `Subscription` RAII 槽位必释放，并在断流/超时后清理半死连接、新消息前自动 `session/cancel` 与回收挂起轮次。
- 修复聊天报错隐藏与红标/异常状态残留：收到错误事件后自动切回对话流滚底展示脱敏截断错误卡片，点击新消息发送或关闭错误卡片时同步复位 `ErrorHiss` 情绪、预测词与悬浮窗「异常」红标。

## [0.9.3] - 2026-12-12

- 改进本地语音播放，修复连续点击 0.6B 试听时旧请求抢播或覆盖新状态的问题，减少流式播放时的尾音丢失。长句生成速度仍受设备性能影响。
- 本地语音引擎按设备支持的 ARM 指令集选择推理库，改善兼容性。
- 养猫模式下，明确指定为文字的消息保持文字。模式 B 的自动语音超过长度限制或在发送前合成失败时，可按原气泡回退到文字。
- 养猫 A、B 通道分别记住网页对话地址。升级后请分别确认对话，两个通道仍共用系统 WebView 的登录状态。
- 本机 PRoot 观测台新增首字延迟、输出速率和上下文用量，估算值单独标明。
- 修复部分会话串线、重复消息合并、附件处理和断点续传问题，改善模型安装中断后的恢复。

## [0.9.2] - 2026-12-11

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 修复模式 B 无头 Linux QQ 盒子死锁与刷新二维码无效（#88）：废除 NAPCAT_QUICK_ACCOUNT 并 unset 三变量，改用 -q <uin>（失败回退生码）与 enableQuickLogin=false 直出生码，消除黑帧误报并修复 JSONObject.NULL
- 修复 1.7B 流式试听偶发卡顿/顿挫（#89）：StreamingPcmAudioPlayer 新增 ~1.5s 自适应起播预缓冲（0.6B 保持 0 预缓冲秒开口）与 2ms 跨块接缝斜坡平滑
- 移除手机操控 / ADB 执行成功后的巨型绿色 Toast 刷屏并加全局有界单行截断（<= 160 字符 UTF-8 安全截断）

## [0.9.1] - 2026-12-11

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 修复 0.6B-Base 真机合成失真/鬼叫：根治 CodePredictor ggml_gallocr 内存覆写残差码本塌缩并优化默认采样参数
- 免 Root 高频大核自动绑定 + 全链路 24kHz AudioTrack MODE_STREAM 真流式边算边播（<50ms 瞬断与零重叠互斥）
- 100% 原创哈基米 (hakimi) 默认音色上线 + 老设备免重下静默迁移 + 静态隐私隔离门禁
- 离线语音工坊口碑与交互精修：试听严禁静默回退系统 TTS、高配机单装 1.7B 直接流式朗读与中文自定义音色名原子持久化

## [0.9.0] - 2026-12-11

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 待补充本公测版本核心变更与修复项。

## [0.8.7] - 2026-12-11

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 「始终免确认（AlwaysExempt）」全放开底层 ADB Shell 直通 run_shell_raw，普通模式新增只读 logcat -d 白名单并同步 UI 与 MCP 描述
- 根治模式 B NapCatQQ 7 秒挂载竞态（追踪 activeNapcatMounted 安全重启保留 /root/.config/QQ 且不误杀 agy acp），阻断 QQ 热更目录（3.2.36-*）绕过挂载并新增 UI 一键重启挂载按钮
- 修正模式 B 在线状态判定（connected = running && logged_in_online && onebot_reachable），从 /get_login_info 回写实际 user_id/nickname 并透出 lastError
- 新增 128 条有界出站投递回执表（neko_cat_status.recentDeliveries）与 waitResultMs（0..=15000）毫秒级唤醒，覆盖模式 A/B 出站投递全链路

## [0.8.6] - 2026-12-11

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- Verification Required 双通道识别与 64KiB 只读提取 Google 官方链接一键跳转验证
- DSH Go 风格三段式规则引擎（应用名单 / 确认方式 / 解除限制）与 120s oneshot 就地审批、中文 ACTION_SET_TEXT 输入与 pm list users 只读放行
- 后台虚拟屏默认开启 + DSH Go 5 项悬浮条（闲置透明度/自动收起/触摸穿透流光/多厂商系统灵动岛/完成后返回 Gemineko）
- 本机 PRoot 与模式 B 无头全面置顶优先 + 容器按需挂载 NapCatQQ v4.18.42 原生打通文字/语音条/图片/文件全闭环，底部自动语音条文案同步覆盖双通道

## [0.8.5] - 2026-12-10

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 模式 B 无头 Linux QQ 盒子弹窗支持零膨胀纯 Kotlin LocalSocket + X11 XTEST 所见即所得触摸点击、FIT_CENTER 坐标映射与双拍自动刷新 (item:71)
- 新增 7 态登录识别（精确区分历史账号待点登录与已登录在线），清除设置页状态卡内部路径与同义词堆叠
- 修复 NekoChannelStateChanged { connected: false } 误覆写模式 B 运行态回归

## [0.8.4] - 2026-12-10

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 根治模式 B 无头 Linux QQ 盒子启停误杀共用 ubuntu24 rootfs 的 agy 追踪进程 (ENOSYS)
- 本机 PRoot 新增 process_group(0) 隔离、child.wait() 后台退出监听、瞬时孤儿清理与独立「本机 PRoot 引擎进程已退出」一键重启恢复卡片（同步防护 Android 17 PPK 查杀）

## [0.8.3] - 2026-12-10

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 修复模式 B PRoot /dev/shm: Permission denied：为全部 PRoot 命令构造器在 -b /dev 后统一绑定私有可写目录 proot_tmp/shm:/dev/shm，并加固路径穿越校验
- 加固 apt/dpkg/X11 安装与启动脚本：新增 [ -d /dev/shm ] 守卫、chmod 1777/700、APT::Sandbox::User 与 DNS 兜底、dpkg --configure -a 非交互选项、XDG_RUNTIME_DIR 与 /etc/machine-id 兜底及 X11 套接字就绪轮询
- 增加二维码渲染就绪轮询（过滤 <12KB 未渲染纯白占位帧与纯黑 Xvfb 帧缓冲）、修复 Electron/QQ 存活探测误判与 /proc 整棵进程树干净清理，并补齐 Rust proptest 与 Kotlin 120 组确定性种子属性测试

## [0.8.2] - 2026-12-10

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 默认零音频彻底静默：移除 APK 内置 15 个摸头 MP3（assets/audio/ 为 0 条目），新增 GitHub Release 公网按需语音包下载、断点续传、取消、SHA-256 校验与一键清理管理
- 清晰滑动 Switch 开关（已开启/已关闭）与 AI 手机操控 4 分类过滤胶囊 + 手风琴折叠卡片，同步上线有界果冻微动效与系统级极轻触觉微震
- ControllerLoop 解耦实现无障碍设置 9ms 级秒开；严格隔离模式 A/B 状态并修复模式 B Linux QQ 3.2.32 arm64 404 下载源且接入 SHA-256 校验；完成 SVG 图标对齐、防挤压留白/去重与扁平手风琴 3 处 UI 精修

## [0.8.1] - 2026-12-10

配套桌面端 **Gemineko Hive `v1.2.10+`**：

### Added & Fixed
- 全局高频操作接入 ActionGate 防连点在途锁、按钮内联忙碌态与 2 秒去重 Toast，消除连点连弹与零反馈体验
- 工作区管理与本机存储挂载新增双端目录浏览选择器（本机 4 快捷根入口 + 桌面 Sidecar /api/mobile/fs/list），修复窄屏 WORKSPACES 裁切
- 后台虚拟屏重构为三态灵动岛（居中挖孔贴合与状态栏安全避让，空闲 2 秒自动完全隐藏，点击展开 248dp 圆角实时预览卡）
- 修复桌面桥接 ask_question 503 诊断与语音回环测试，通过 16KB ELF 对齐与真机零崩溃验证

## [0.8.0-beta.17] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 在「新星轨」空态面板新增新对话工作区直选条（横向快切胶囊 + 独立弹窗），并将新会话目标工作区与星图抽屉「全部工作区」会话列表彻底解耦 (#83)；完整包含本机 PRoot 自定义工作区挂载 (#81) 与分身语音气泡静音内录/c2c投递修复 (#82)

## [0.8.0-beta.16] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 本机 PRoot 引擎支持自定义工作区目录与手机公共存储 (/storage/emulated/0) 挂载 (#81)
- 修复分身 QQ 原生语音气泡静音内录（mt6991 HW_SRC_0 + DSP AEC 旁路 + 响度归一）、好友 c2c 投递与 Shizuku+ 6.65s IPC 卡滞 (#82)

## [0.8.0-beta.15] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Fixed
- 修复手机脱离局域网切至云中继后 Sidecar 反向通道假活断连：处于 `CloudSshRelay` 路由且旧子进程仍存活但 SSE 断流时强制重建中继与 `/api/mobile/events` 订阅，保障 `mobile_rpc` 与 `push_apk` 持续在线；
- 修复 Gemini 网页大脑重启或切开关后每次只回一句话就新开新会话的问题（持久化恢复活跃 `/app/<chatId>` 会话 URL），并兼容移动版窄屏侧栏纯齿轮 `⚙` 设置按钮识别。

## [0.8.0-beta.14] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 打通「基米猫小号」原生 QQ 语音条主动群发与被动自动语音回复全链路，异常或缺少数字 UIN 时自动无感降级为文字气泡；
- 升级 Root 纯数字硬件内环回直传，静音双 SmartPA 功放与物理数字硅麦并关闭通话回声对消算法，彻底消除外放泄音与水音（`finally` 内无条件可逆恢复）；
- 根治 Shizuku / ADB 后台虚拟屏重连后遗留 `PrivilegedDisplayMain` 进程占用全局 `UiAutomation` 导致 `already registered!` 失败的真机 Bug。

## [0.8.0-beta.13] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Fixed
- 彻底实现 TTS 多厂商配置与 Keystore 密钥完全隔离（每家独立 `profiles` 与加密密钥槽位），切换厂商不再串用旧 Endpoint 或密钥。

## [0.8.0-beta.12] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 新增云端 TTS 在线音色目录实时拉取（Gemini / ElevenLabs / MiniMax / OpenAI 兼容网关）与通义千问 10 款预设音色；首页迎宾快选条顺位第 1 置入「编排」模式；
- 对齐 7 家云端 TTS 最新官方 HTTP API 规范，彻底修复主号打字窗口被分身猫娘误插字的隔离漏洞（Display 0 Fail-Closed + 草稿保护），修复桌面直连关闭后不触发自动语音朗读及试听播放器启动失败的问题。

## [0.8.0-beta.11] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added
- 全量多厂商云端 TTS（新增通义千问 / ElevenLabs）、快捷音色胶囊与养猫专属语音音色覆写；
- 扩展模式 A 分身 QQ 全功能社交动作（发文件、原生语音气泡、加删好友、加退群）及防 Prompt Injection 安全门禁。

## [0.8.0-beta.10] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 模式 A 支持直接填写不可变 QQ 号 / 群号，通过后台虚拟屏自动探测真实昵称并直达投递；修复 Android 17 `inspect_tree` 节点为空及 Gemini 网页端明文 `http://` 跳转报错与一键开通 Task 云电脑权限。

## [0.8.0-beta.9] - 2026-12-08

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added
- 上线「不打扰后台隔离虚拟屏」全栈闭环（Shizuku / Root 自动降维 `uid 2000` / 无线 ADB 三通道、全能交互画中画控制窗及 `phone_virtual_display` MCP 工具）。

## [0.8.0-beta.8] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 修复本机 PRoot 工具/MCP 权限策略（默认只读免密、全部自动放行、逐次确认）及 AllowSession 回退无效 optionId、固定审批弹窗停靠栏
- 修复 Android 17 / 荣耀 MagicOS Shizuku 包可见性与防混淆、四引擎读屏视图树路由与固定 TCP 热重连
- 修复步骤胶囊失败误标绿对勾与误触全绿庆祝语音、断线自动 session/load 续接上下文及 Working 计时器防卡死

## [0.8.0-beta.6] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.9+`**：

### Added & Fixed
- 修复多台 Android 设备（手机与平板）同时连接同一桌面 Sidecar 互相顶掉线的问题：每台设备自动生成并持久化唯一 sidecar_device_id，读取真实厂商/型号作为设备名称（AEmbers/gemineko-app#71），并配套 Gemineko Hive v1.2.9+ 旧版占位 ID 防互踢兼容兜底（AEmbers/gemineko-hive#52）。

## [0.8.0-beta.5] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.8+`**：

### Added & Fixed
- **修复 MCP Streamable HTTP 会话与 JSON Schema 兼容性（#4）**：同一会话内恒定保持 `Mcp-Session-Id`（仅 `initialize` 首次签发，优先沿用请求头携带值）、`202 Accepted` 空响应体不再附带 `Content-Type: application/json`，并将 `widgetSlots.additionalProperties` 数组型 `"type": ["string", "null"]` 改为 `"type": "string"` 兼容严格 JSON Schema 校验；
- **零依赖原生视频播放器 `VideoPlayerActivity`**：接入文件阅读器与 `FileProvider` 权限配置，修复手机端点击 `.mp4` 等视频/文件无法打开的问题；
- **星图抽屉会话管理增强**：支持长按/右键唤出操作菜单，完成会话归档、取消归档、重命名与删除（含桌面端双向同步与本地覆盖持久化）；
- **AskQuestionCard 交互优化**：去除自定义输入框外置 4 按钮，改为长按/右键唤出悬浮操作胶囊；新提问到达时自动强制滚底。

## [0.8.0-beta.4] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.7+`**：

### Fixed
- 修复本机 PRoot `agy` 模式下无法挂载 26 个内置 MCP 工具的问题：扩展 `McpServerSpec` 支持 HTTP 变体，自动向 `HostKind::LocalProot` 注入 `"gemineko-mobile"` 并同步写入 guest 内 `mcp_config.json`，`gemineko-mcp` 支持同端口协议嗅探与 Streamable HTTP。

## [0.8.0-beta.3] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.6+`**：

### Added & Fixed
- 音频预览播放器改用独立 `MediaPlayer`（进度条 Seek / `-5s` / `+5s` / 系统打开），支持全类型文件流式下载与系统应用/安装器唤起；
- 输入框 `/` 同步桌面插件与 Skills 斜杠命令，`@` 补全工作区文件；
- 配合桌面端实时捕获异常终止错误并展示恢复建议；修复 Android 中文字体 LaTeX 豆腐块与横向滑动主轴锁定。

## [0.8.0-beta.2] - 2026-12-07

配套桌面端 **Gemineko Hive `v1.2.5+`**：

### Added & Fixed
- 新增统一 Root/临时 Root & Shizuku 权限中枢与 26 内置 MCP 工具；打通 4G/5G 反向 RPC 隧道与电脑一键远程推 APK；新增桌面直连一键打断、单会话遥测同步抽屉、宽 Markdown 表格横向滚动与主轴锁定、运行中排队/急发移入设置及悬浮窗四级 0 弹窗无感截屏。

## [0.7.0-beta.5] - 2026-12-06

配套桌面端 **Gemineko Hive `v1.2.4+`**：

### Added & Fixed
- 云中继断网自动切换与隧道保活加固：SSE 心跳 45s 读超时防半开卡死，全局事件流与日常接口 LAN 失效时自动拉起 SSH/云中继并重试，修复同步云中继配置清空活跃状态及 SSH 建连超时/keepalive（#49）
- 切换会话自动同步模型、角色、推理档位、星系聚焦与配额池（#47）
- Markdown 孤立闭合围栏容错：上游截断遗留裸围栏时不再吞掉后续正文（#46）


## [0.7.0-beta.2] - 2026-12-05

配套桌面端 **Gemineko Hive `v1.2.2+`**：

### Added & Fixed
- **双池配额真实同步**：接入桌面端 `/api/mobile/status` 下发的 `quotaPools`（Gemini / Claude 双池余量与重置时间），手机观测台配额条实时刷新；
- **默认浅色主题 & 精简外观**：新装默认 `prism-atelier` 浅色模式，移除「双子星座剧场开屏」「角色换装皮肤」「12 枚控件彩蛋图鉴」与跨端外观/成就同步按钮；
- **桌宠悬浮窗定制**：默认尺寸收敛为 `56dp`，支持「小 (44dp) / 中 (56dp) / 大 (72dp)」调节与自定义导入 `PNG / GIF / APNG` 贴图；
- **DeepSeek TTS 支持**：语音朗读新增 DeepSeek TTS 接口选项；
- **手机端特化内置 MCP（15 工具）**：新增 `mobile_studio_get_capabilities`、`mobile_studio_configure_pet`、`mobile_studio_configure_tts`、`mobile_studio_apply_preset`。

## [0.7.0-beta.1] - 2026-12-05

首个公开测试版（需配套桌面端 **Gemineko Hive `v1.2.1+`**）：

### Highlights
- **L1 桌面原生直连与实时流式体验**：
  - 接入 `90 ms` 实时助手正文分片预览（`live_preview`）与 `200 ms` 底层轮询对齐，并新增桌面端与手机端双重 DOM 噪声拦截守卫；
  - 支持 `ask_question` 多选题原生渲染与回传、`update_steps` 任务步骤进度清单卡片（`ContentBlock::Steps`）原地实时刷新，以及 `carousel` 多图轮播卡片原生渲染；
  - 星图「● 运行中」会话状态高亮与筛选计数、主机列表桌面直连置顶、宿主机虚拟网卡黑洞 IP 自动过滤及切回前台隧道静默自愈。
- **效率与跨端独立体验**：
  - 完整 `/` 斜杠命令补全浮层、GPUI 就地文本选字与复制悬浮胶囊、按主机分桶会话缓存；
  - 桌面端与手机端主题配色及控件槽位完全独立互不覆写（保留手动单向拉取入口）；
  - 开放多厂商自配语音朗读接口（系统离线 / OpenAI 兼容 / Gemini TTS / MiniMax / 字节豆包）与正文自动清洗。
- **发布工程与安装体验**：
  - 启用正式 Release 签名密钥、16KB ELF 页对齐校验与体积/死区构建门禁，并接入公开仓 OTA 检查更新通道。
