# HEARTBEAT.md

# 心跳检查任务

## 提醒功能（每 30 分钟检查一次）

检查 `wiki/reminders/pending_notifications.json`，如果有待发送通知，立即发送。

### 执行步骤

1. 读取 `wiki/reminders/pending_notifications.json`（跨平台路径）
2. 如果有 `status: "pending"` 的通知：
   - 用 `message` 工具发送到微信（`channel: "wechat-access"`）
   - 发送成功后，更新 `status: "sent"`
3. 保存更新后的 `pending_notifications.json`

### 状态跟踪

- 上次检查时间：`memory/heartbeat-state.json` 中的 `lastReminderCheck`
- 如果超过 30 分钟，执行检查

## Auto-fetch 自动抓取（每 2 小时执行一次）

参考 OpenHuman 的 auto-fetch 功能，定时拉取外部数据到 wiki。

### 执行步骤

1. **GitHub 仓库更新** - 运行 `python wiki/scripts/auto_fetch.py`
   - 拉取 4 个仓库的最新 5 条提交
   - 生成 Markdown 到 `wiki/projects/*-updates.md`
   - ✅ 验证：检查生成的文件是否存在且非空

2. **RSS 订阅** - 运行 `python wiki/scripts/fetch_rss.py`
   - 拉取 Hacker News、GitHub Blog、Real Python、MIT Tech Review
   - 生成 Markdown 到 `wiki/daily/rss/YYYY-MM-DD-tag-source.md`
   - ✅ 验证：检查 `wiki/daily/rss/` 目录是否有新文件

3. **Memory Tree 更新** - 运行 `python wiki/scripts/update_index.py`
   - 自动统计文件数量
   - 生成快速导航链接
   - 更新 `wiki/index.md`
   - ✅ 验证：检查 `wiki/index.md` 是否存在

4. **TokenJuice 压缩**（集成到上述脚本）
   - HTML → Markdown 转换
   - 去重大段重复内容
   - 长文本摘要（保留前 2000 字）
   - 降本 80%

### 错误处理

```python
# 伪代码：实际由 OpenClaw Heartbeat 执行
try:
    # 执行 auto_fetch.py
    result1 = run_script("wiki/scripts/auto_fetch.py")
    if not all_files_exist(["psvr2-panel-updates.md", ...]):
        log_error("Auto-fetch 部分文件生成失败")
    
    # 执行 fetch_rss.py
    result2 = run_script("wiki/scripts/fetch_rss.py")
    if not any_files_exist("wiki/daily/rss/*.md"):
        log_error("RSS 订阅失败")
    
    # 执行 update_index.py
    result3 = run_script("wiki/scripts/update_index.py")
    if not file_exists("wiki/index.md"):
        log_error("Memory Tree 更新失败")

except Exception as e:
    log_error(f"Auto-fetch 执行失败: {e}")
```

### 状态跟踪

- 上次执行时间：`memory/heartbeat-state.json` 中的 `lastAutoFetch`
- 如果超过 2 小时，执行检查
- 执行结果：`memory/heartbeat-state.json` 中的 `lastAutoFetchStatus`（success/partial/failed）

---

## 语音日记标签提取（每 2 小时检查一次）

检查今天的日记是否有标签，如果没有，自动提取并添加。

### 执行步骤

1. 读取今天的日记文件：`wiki/daily/YYYY-MM-DD.md`（跨平台路径）
2. 检查是否已有标签（开头是否有 `#标签:`）
3. 如果没有标签：
   - 运行 `python wiki/scripts/tag_extractor.py`（跨平台路径）
   - 自动提取并添加标签
4. 如果已有标签：跳过

### 验证

- ✅ 检查标签是否成功添加（再次读取文件，确认 `#标签:` 存在）
- ✅ 记录提取的标签到 `memory/heartbeat-state.json` 中的 `lastExtractedTags`

### 状态跟踪

- 上次检查时间：`memory/heartbeat-state.json` 中的 `lastTagExtraction`
- 如果超过 2 小时，执行检查

---

## 联动功能（每 2 小时执行一次）

### Stock-CrewAI 交易摘要同步

1. 运行 `python wiki/scripts/stock_sync.py`
   - 从 Docker 容器日志提取持仓摘要（带重试逻辑）
   - 数据验证和趋势分析
   - 风险提示（总收益/单个持仓亏损超阈值）
   - 写入 `wiki/daily/YYYY-MM-DD-stock-crewai.md`
   - 生成 JSON 数据文件到 `wiki/stock-dashboard/data/YYYY-MM-DD-stock-crewai.json`
   - ✅ 验证：检查生成的文件是否存在

2. **Stock Dashboard 数据更新**
   - 确保 `wiki/stock-dashboard/data/` 目录存在
   - 将生成的 JSON 文件复制到 `wiki/stock-dashboard/data/YYYY-MM-DD-stock-crewai.json`
   - 如果 `stock_sync_optimized.py` 未生成 JSON，则修改脚本添加 JSON 输出功能
   - ✅ 验证：检查 `wiki/stock-dashboard/data/` 目录下是否有今日数据文件

### Git 仓库状态监控

1. 运行 `python wiki/scripts/git_monitor.py`
   - 扫描所有 Git 仓库状态
   - 生成 `wiki/projects/git-status.md`
   - ✅ 验证：检查 git-status.md 是否更新

### Claude Harness 心跳守卫

1. 运行 `python wiki/scripts/harness_guard.py`
   - 检查 claude-harness 是否运行
   - 如果未运行，自动重启
   - 写入 `wiki/projects/claude-harness-health.md`
   - ✅ 验证：检查健康状态文件是否存在

### 状态跟踪

- 上次执行时间：`memory/heartbeat-state.json` 中的 `lastLinkage`
- 如果超过 2 小时，执行检查
