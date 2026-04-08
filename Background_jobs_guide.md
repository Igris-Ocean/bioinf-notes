# 后台运行长任务（SSH 安全）/ Running Long Jobs in the Background (SSH-safe)

以交互方式（非 PBS 队列）运行长流程任务时，SSH 连接断开会导致进程被终止。常见的两种解决方案：
When running long pipeline jobs interactively (not via PBS), the process will be killed if your SSH connection drops. Two common solutions:

## 方案一：`screen`（推荐）/ Option 1: `screen` (recommended)

`screen` 在服务器上创建持久化会话，可随时脱离连接、断开 SSH、关闭电脑，之后再重新连接继续工作。
`screen` creates a persistent session on the server. You can detach, disconnect SSH, shut down your computer, and reconnect later.

```bash
# 创建命名会话 / Create a named session
screen -S csubst_run

# 在会话内运行命令 / Run your command inside the session
conda activate csubst
bash jobs/run_pipeline.sh --gene MDA5_mam

# 脱离会话：按 Ctrl+A，再按 D / Detach: press Ctrl+A, then D
# （任务在服务器上继续运行）/ (the job keeps running on the server)

# 之后重新连接（即使从其他 SSH 会话）/ Reconnect later (even from a different SSH session)
screen -r csubst_run

# 列出所有会话 / List all sessions
screen -ls

# 删除不再需要的会话 / Kill a session you no longer need
screen -X -S csubst_run quit
```

要点：
- 会话运行在**服务器**上，而非本地机器——关闭笔记本不会影响任务
- 可以创建多个命名会话（如 `screen -S gene1`、`screen -S gene2`）
- 若 `screen -r` 提示"attached elsewhere"，用 `screen -rd csubst_run` 强制重连

Key points:
- The session lives on the **server**, not on your local machine — closing your laptop does not affect it
- You can have multiple named sessions (e.g., `screen -S gene1`, `screen -S gene2`)
- If `screen -r` says "attached elsewhere", use `screen -rd csubst_run` to force reattach

## 方案二：`nohup` / Option 2: `nohup`

`nohup`（"no hang up"）可在 SSH 断开后保持命令持续运行，并将输出重定向到日志文件。
`nohup` ("no hang up") keeps a command running after SSH disconnects, redirecting output to a log file.

```bash
# 后台运行并记录日志 / Run in background with output logging
nohup bash jobs/run_pipeline.sh --gene MDA5_mam > run.log 2>&1 &

# 检查是否仍在运行 / Check if it's still running
ps aux | grep run_pipeline

# 实时跟踪日志 / Follow the log in real time
tail -f run.log

# 终止进程 / Kill the process if needed
kill <PID>        # 正常终止 / graceful
kill -9 <PID>     # 强制终止 / force
```

要点：
- 无法重新附加查看实时输出——只能通过 `tail -f` 查看日志
- `> run.log 2>&1` 同时捕获 stdout 和 stderr；不加此参数则输出写入 `nohup.out`
- 末尾的 `&` 会立即将进程放到后台

Key points:
- You cannot reattach to see live output interactively — only via `tail -f` on the log
- `> run.log 2>&1` captures both stdout and stderr; without this, output goes to `nohup.out`
- The trailing `&` puts the process in the background immediately

## 如何选择？/ Which to use?

| | `screen` | `nohup` |
|---|---|---|
| 重连实时输出 / Reattach to live output | 是 / Yes | 否（仅日志）/ No (log file only) |
| 多任务管理 / Multiple jobs | 命名会话 / Named sessions | 多次调用 / Multiple `nohup` calls |
| 上手难度 / Ease of use | 略需学习 / Slightly more to learn | 一行搞定 / One-liner |
| 适用场景 / Recommended for | 交互监控、长期运行 / Interactive monitoring, long runs | 挂起即走的任务 / Fire-and-forget jobs |

对于可能需要途中检查进度的流程任务，`screen` 通常更方便。
For pipeline runs where you might want to check progress, `screen` is generally more convenient.
