## 任务背景
用户要制作通用鼠标控制skill，并在多台电脑间通过Git共享MEMORY.md实现"同一个龙虾"体验。
## 执行过程
1. pyautogui安装失败，改用AppleScript方案
2. 修复AppleScript语法，测试移动/点击成功
3. 打包mouse-control skill到~/.qclaw/skills/
4. 初始化Git同步，关联gitee远程仓库
5. 处理本地与远程MEMORY.md冲突（内容相似，保留远程）
6. 编写sync.sh同步脚本和merge_memory.py合并工具
7. 创建memory-sync skill，首次push成功
## 关键结果
- mouse-control skill：~/.qclaw/skills/mouse-control/，支持move/click/scroll/drag/type/key
- memory-sync skill：~/.qclaw/skills/memory-sync/，含sync.sh和智能合并工具
- Git仓库已关联：gitee.com/cpufreestyle/openclaw-memory
- 本地备份分支：local-backup
## 结论建议
两个skill均已完成。鼠标skill首次使用需授权辅助功能。另一台电脑需clone仓库到workspace路径，可配置cron定时同步。