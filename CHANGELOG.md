# CHQ Agnes Studio Web - 更新日志

## [2.0.0] - 2026-07-13
### 完全重写
- 全新深色科技感 UI，青绿色(#00d4aa) + 紫色(#7c5cff) 配色方案
- 左侧导航栏，7 个功能模块完整实现

### 功能模块
- 文生图：支持 1K/2K 尺寸，5 种画面比例 (16:9/9:16/1:1/4:3/3:2)
- 图生图：图片上传转 base64，extra_body.image 数组传参
- 文生视频：异步任务提交 + 每 10 秒轮询（最多 60 次/10 分钟超时），进度条与状态日志
- 图生视频：图片上传 + 运镜描述，异步轮询
- 多图关键帧动画：支持 2-8 张关键帧，extra_body.mode:"keyframes" 模式
- AI 故事编剧：agnes-2.0-flash 对话模型，system prompt 引导输出 JSON 分镜剧本
- 故事视频生成：自动调用文生图生成场景图 + 文生视频生成每个分镜视频片段

### 技术改进
- 视频轮询独立进度面板（状态徽章 + 进度条 + 轮询日志）
- 图片预览模态框（点击放大）
- 移动端 iOS Safari 完全适配（safe-area-inset、触摸滚动、汉堡菜单）
- API Key 选择面板（2 个预设 + 自定义）
- 生成历史 localStorage 持久化（最多 80 条）
- 完善的错误处理与 Toast 通知
- 纯静态单文件，GitHub Pages 可直接部署
- Ctrl+Enter 快捷生成，Escape 取消/关闭

### 版权
© 2026 Richard Chen Chenhongqiang. All Rights Reserved. | Powered by Agnes AI | CHQ Technologies Inc.

## [1.0.0] - 2026-07-13
### 新增
- 首次发布
- 文生图功能（支持多种尺寸、数量、反向提示词）
- 图生图功能（支持图片上传、编辑强度调节）
- 文生视频功能（支持时长、分辨率、音频描述）
- 图生视频功能（支持图片转动态视频）
- 多图关键帧动画（支持2-8张关键帧）
- 异步任务轮询机制
- API Key 配置面板（含2个预设密钥）
- 生成历史记录（localStorage持久化）
- 移动端iOS Safari适配
- 响应式设计（桌面/平板/手机）

### 版权
© 2026 Richard Chen Chenhongqiang. All Rights Reserved. | CHQ Technologies Inc.
