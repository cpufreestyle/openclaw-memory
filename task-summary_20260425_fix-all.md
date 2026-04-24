# 全量修复 — 2026-04-25 07:30

## 目标
修复所有有问题的服务和应用

## 修复清单

| # | 问题 | 根因 | 修复 |
|---|------|------|------|
| 1 | Hermes Gateway API 超时 | LM Studio 模型换成了 qwen3.6-27b（内存不足无法加载）| 改回 qwen3.6-35b-a3b-uncensored-wasserstein，context=32768 |
| 2 | NextChat 未运行 | 未启动 | 用 standalone 模式启动 `node .next/standalone/server.js` |
| 3 | Snake Game Web 未运行 | http.server 进程已退出 | 重启 `python3 -m http.server 8080` |
| 4 | Clipboard Fixer tkinter 报错 | 系统 Python 3.9.6 tkinter 不兼容 macOS 26 | 安装 brew python-tk@3.12，用 python3.12 启动 |

## 最终状态（全部 ✅）

- LM Studio: 端口 1234, qwen3.6-35b, CONTEXT=32768
- Hermes Gateway: 端口 8000, API 正常回复
- NextChat: 端口 3000, HTTP 200
- Snake Game: 端口 8080, HTTP 200
- Clipboard Fixer: PID 6699, python3.12 运行中
- JDK 21: ✅
- Android SDK: 2 个平台 (android-34, android-36)
- Homebrew: 5.1.7

## 未解决

- iOS Simulator: 无可用 runtime，需在 Xcode > Settings > Components 中下载
