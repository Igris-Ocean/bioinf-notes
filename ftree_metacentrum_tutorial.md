# 在 Metacentrum 上自制 `ftree` 假树命令教程

这个教程教你如何在 **Metacentrum** 上做一个类似 `tree` 的命令，用来以“树状结构”查看目录层级。  
命令名称是：`ftree`（fake tree 😄）。

---

## 1. 原理说明

Metacentrum 上没有 `tree` 命令，也不允许你在系统的只读 conda 里随便安装新软件。  
我们用的是组合命令：

```bash
find . -maxdepth 3 -print | sed 's;[^/]*/;|____;g;s;____|; |;g'
```

它的作用是：让 `find` 打印出来的路径，转换成用 `|____` 画出来的树状结构。

- `find . -maxdepth 3 -print`：列出当前目录下最多 3 层的所有路径
- `sed 's;[^/]*/;|____;g;s;____|; |;g'`：把每一层的目录名替换成带缩进的树形结构

---

## 2. 一次性临时使用（不用改配置）

如果你只是 **临时想看一下当前目录结构**，可以直接在目标目录里运行：

```bash
find . -maxdepth 3 -print | sed 's;[^/]*/;|____;g;s;____|; |;g'
```

说明：

- `.`：表示当前目录
- `-maxdepth 3`：最多显示 3 层目录（可以改成 2、4 等）
- 这条命令只在当前这一次终端操作中生效，不会保存为命令。

---

## 3. 永久添加 `ftree` 命令（推荐）

如果你觉得这个命令好用，可以把它写进你的 `~/.bashrc`，以后随时可以用。

### 3.1 编辑 `~/.bashrc`

在终端里执行：

```bash
nano ~/.bashrc
```

会打开一个编辑器界面，在文件 **最后一行后面** 加上这一段：

```bash
ftree () {
    local target="${1:-.}"
    local depth="${2:-0}"

    if [ "$depth" -gt 0 ] 2>/dev/null; then
        find "$target" -maxdepth "$depth" -print | sed 's;[^/]*/;|____;g;s;____|; |;g'
    else
        find "$target" -print | sed 's;[^/]*/;|____;g;s;____|; |;g'
    fi
}
```

### 3.2 在 nano 里保存并退出

在 nano 底部你会看到类似这样的提示：

```text
^O Write Out    ^X Exit    ...
```

- **保存文件**：按 `Ctrl + O`  
  （按住 `Ctrl` 再按字母 `O`）
  - 看到 `File Name to Write: /storage/brno2/home/你的用户名/.bashrc`
  - 直接 **按回车** 确认
- **退出 nano**：按 `Ctrl + X`

---

## 4. 让新命令在当前 shell 里生效

刚刚改的是配置文件，要让当前终端知道这个新命令，需要执行：

```bash
source ~/.bashrc
```

执行完之后，就可以用 `ftree` 了。

> 以后新开一个终端，通常会自动读取 `~/.bashrc`，`ftree` 会自动可用。  
> 如果偶尔提示：
>
> ```bash
> ftree: command not found
> ```
>
> 再手动执行一次：
>
> ```bash
> source ~/.bashrc
> ```

---

## 5. `ftree` 使用方法

`ftree` 的参数规则是：

```bash
ftree [目录] [层数]
```

- 第一个参数：要查看的目标目录（省略时默认为当前目录 `.`）
- 第二个参数：最大层数（省略或写 0 表示不限层数）

### 5.1 常用示例

```bash
# 在当前目录下看所有层级（可能会比较长）
ftree

# 在当前目录下只看 2 层
ftree . 2

# 查看上一级目录的结构，最多 3 层
ftree .. 3

# 查看某个具体目录（举例）
ftree ~/Inflammasome/AncestralState 3
```

---

## 6. 小结

- Metacentrum 上不能随便安装 `tree`，但可以用 `find + sed` 自制一个 **`ftree` 假树命令**。
- 把 `ftree` 函数写入 `~/.bashrc` 后：
  - 大部分情况下，新开终端直接可以用 `ftree`。
  - 偶尔不行时，执行：`source ~/.bashrc`。
- 建议你把这个 `.md` 文件保存到一个固定的“工具/笔记”目录，方便以后翻出来看。

祝你在集群上愉快地“看树” 🌳
