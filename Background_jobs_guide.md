# Running Long Jobs in the Background (SSH-safe)

When running long pipeline jobs interactively (not via PBS), the process will be killed if your SSH connection drops. Two common solutions:

## Option 1: `screen` (recommended)

`screen` creates a persistent session on the server. You can detach, disconnect SSH, shut down your computer, and reconnect later.

```bash
# Create a named session
screen -S csubst_run

# Run your command inside the session
conda activate csubst
bash jobs/run_pipeline.sh --gene MDA5_mam

# Detach: press Ctrl+A, then D
# (the job keeps running on the server)

# Reconnect later (even from a different SSH session)
screen -r csubst_run

# List all sessions
screen -ls

# Kill a session you no longer need
screen -X -S csubst_run quit
```

Key points:
- The session lives on the **server**, not on your local machine — closing your laptop does not affect it
- You can have multiple named sessions (e.g., `screen -S gene1`, `screen -S gene2`)
- If `screen -r` says "attached elsewhere", use `screen -rd csubst_run` to force reattach

## Option 2: `nohup`

`nohup` ("no hang up") keeps a command running after SSH disconnects, redirecting output to a log file.

```bash
# Run in background with output logging
nohup bash jobs/run_pipeline.sh --gene MDA5_mam > run.log 2>&1 &

# Check if it's still running
ps aux | grep run_pipeline

# Follow the log in real time
tail -f run.log

# Kill the process if needed
kill <PID>        # graceful
kill -9 <PID>     # force
```

Key points:
- You cannot reattach to see live output interactively — only via `tail -f` on the log
- `> run.log 2>&1` captures both stdout and stderr; without this, output goes to `nohup.out`
- The trailing `&` puts the process in the background immediately

## Which to use?

| | `screen` | `nohup` |
|---|---|---|
| Reattach to live output | Yes | No (log file only) |
| Multiple jobs | Named sessions | Multiple `nohup` calls |
| Ease of use | Slightly more to learn | One-liner |
| Recommended for | Interactive monitoring, long runs | Fire-and-forget jobs |

For pipeline runs where you might want to check progress, `screen` is generally more convenient.
