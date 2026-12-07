# Changelog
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
