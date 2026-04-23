# 2026-04-20：记忆系统启用

## 用户身份与偏好

- 使用 LM Studio 运行本地 AI 模型
- 使用无审核版本的 AI 模型

## 账号信息

### Gitee
- URL: https://gitee.com/cpufreestyle
- Token: `0d777ace25aaea0cc2240f5a68d24cf5`
- Phone: 13661621468
- 仓库列表（共14个）：
  - Virtual-Display-Driver（私有，Windows虚拟显示器）
  - network-reset-tool、c-drive-cleaner、clipboard-fixer、remove-internal-tool
  - crab-assistant（OpenClaw相关）
  - hunyuan-hyworld（腾讯混元HY-World 3D）
  - lottery-app、marble-3d-service、snake-game（Android）
  - openclaw-memory、tool-remove-internal-words、sanguosha-assistant
  - Tool-for-Removing-Internal-Words-from-Entire-Documents

### GitHub
- 账号信息待补充（未找到token）

## GitHub → Gitee 同步
- 两台电脑已设置 GitHub Actions 自动同步（GitHub → Gitee）
- 同步范围：所有仓库

## 技术环境

- 设备为 macOS M 系列芯片（ARM64）
- 本地 AI 服务架构：NextChat (:3000) → Hermes Gateway (:8000) → LM Studio (:1234)
- 使用 Rokid 插件（rokid-openclaw-gateway-compatible）接入 OpenClaw，linkCode: 7677
- 技术栈：Python、tkinter（图形界面）、Android APK 开发

## NextChat 项目
- 项目位置：`~/lobe-chat/nextchat/`
- Next.js 应用，已配置 Tauri 打包（src-tauri）
- 连接 Hermes Gateway（端口 8000）使用本地 LM Studio 模型
