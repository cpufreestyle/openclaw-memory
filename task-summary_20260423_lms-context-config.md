# LM Studio Context Length 配置修复

## 问题

Hermes Gateway 报错：
```
n_keep: 11612 >= n_ctx: 4096
```

LM Studio 模型加载时使用默认 context=4096，无法容纳 Hermes 的 system prompt（约 11612 tokens）。

## 解决方案

### 1. 即时修复（CLI）

```bash
~/.lmstudio/bin/lms unload <model>
~/.lmstudio/bin/lms load <model> -c 32768 --gpu=off -y
```

### 2. 持久化配置

更新了以下配置文件：

| 文件 | 修改 |
|------|------|
| `~/.lmstudio/.internal/user-concrete-model-default-config/.../Qwen3.6-35B-A3B-Uncensored.Q2_K_P.gguf.json` | contextLength: 262144 → 32768 |
| `~/.lmstudio/.internal/user-concrete-model-default-config/.../gemma-4-26B-A4B-it-ultra-uncensored-heretic-Q4_K_S.gguf.json` | contextLength: 262144 → 32768 |
| `~/.lmstudio/.internal/user-concrete-model-default-config/.../Qwen3.6-27B-Uncensored-HauhauCS-Aggressive-Q5_K_P.gguf.json` | contextLength: 262144 → 32768 |
| `~/.lmstudio/conversations/1776782984650.conversation.json` | instanceLoadTimeConfig.contextLength: 4096 → 32768 |

### 3. 验证

```bash
$ ~/.lmstudio/bin/lms ps
IDENTIFIER                                CONTEXT
qwen3.6-35b-a3b-uncensored-wasserstein    32768   ✅
```

## 当前状态

| 组件 | 端口 | 状态 |
|------|------|------|
| LM Studio | 1234 | ✅ context=32768 |
| Hermes Gateway | 8000 | ✅ 正常工作 |

## 测试结果

```bash
curl -X POST http://127.0.0.1:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"hermes-agent","messages":[{"role":"user","content":"用一句话介绍自己"}],"max_tokens":200}'
```

返回：
```json
{
  "content": "我是Qwen，一个由阿里云开发的AI助手...",
  "prompt_tokens": 11612,
  "completion_tokens": 81
}
```

## 注意事项

- 32768 是当前可用的最小值（需要 > 11612 system prompt）
- 如果 system prompt 变大，需要相应增加 context length
- Mac mini M 系列芯片，纯 CPU 推理，context 太大会影响速度
