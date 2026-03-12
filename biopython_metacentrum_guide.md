# 在 Metacentrum 上配置自己的 Python + Biopython 环境（含 alias）教程

> 适用于：Metacentrum / mambaforge / conda 环境  
> 目标：在自己的 home 目录下建立可写的 Python 环境，安装 Biopython，并用 alias 简化激活步骤。

---

## 一、基本概念

在 Metacentrum 上：

- `/afs/ics.muni.cz/software/mambaforge/22.9.0-3` 及其下的环境是**公共环境**，普通用户**没有写权限**，不能 `conda install`。
- 自己的环境应该建在 **home 目录** 下（例如 `~/.conda/envs/...`），这样才能自由安装包。

我们要做的就是：

1. 让 conda 知道可以在 `~/.conda/envs` 存放环境；
2. 创建自己的环境（如 `bookworm`）并安装 Biopython；
3. 写一个 alias，日常一条命令就能进入这个环境。

---

## 二、准备工作：加载 mambaforge 模块

登录到 Metacentrum 计算节点后，先加载 mambaforge：

```bash
module add mambaforge
```

确认 `conda` 命令可用：

```bash
conda --version
```

---

## 三、检查当前已有环境（可选）

查看当前所有可见的 conda 环境：

```bash
conda env list
# 或
conda info --envs
```

你会看到很多类似：

```text
base                  *  /afs/ics.muni.cz/software/mambaforge/22.9.0-3
AmberTools22             /afs/ics.muni.cz/software/mambaforge/22.9.0-3/envs/AmberTools22
...
```

这些大多是**公共环境**，路径在 `/afs/...` 下，**不能往里面装包**。  
我们会另外在 `~/.conda/envs` 下建自己的环境。

---

## 四、设置环境目录到自己的 home 下

### 1. 创建本地 env 目录

```bash
mkdir -p ~/.conda/envs
```

### 2. 告诉 conda 这里也是 envs 目录

```bash
conda config --add envs_dirs ~/.conda/envs
```

查看一下设置是否生效：

```bash
conda config --show envs_dirs
```

理想输出中应该包含类似：

```text
envs_dirs:
  - /home/你的用户名/.conda/envs
  - /afs/ics.muni.cz/software/mambaforge/22.9.0-3/envs
```

---

## 五、创建自己的 Python + Biopython 环境

下面以环境名 `bookworm` 为例（可以换成你喜欢的名字）。

### 1. 创建环境时直接安装 Biopython

推荐一次性创建并安装 Biopython，例如：

```bash
conda create -n bookworm python=3.11 biopython
```

如果指定 `python=3.11` 有问题，也可以让 conda 自选版本：

```bash
conda create -n bookworm biopython
```

这一步完成后，环境应当位于：

```text
/home/你的用户名/.conda/envs/bookworm
```

这是你自己的目录，有写权限。

---

## 六、激活环境并测试 Biopython

### 1. 激活环境

```bash
module add mambaforge      # 如果登录后还没加过
conda activate bookworm
```

注意：提示符前面应该变成类似：

```text
(bookworm) taoli_0413@skirit:~$
```

### 2. 检查 Python 和 Biopython

```bash
python -V
which python
python -c "import Bio; print(Bio.__version__)"
```

期望看到：

- `python -V` 输出类似 `Python 3.11.x`
- `which python` 路径在你的 home 目录，如：
  ```text
  /home/taoli_0413/.conda/envs/bookworm/bin/python
  ```
- `python -c "import Bio; ..."` 不报错，并打印出 Biopython 版本号

如果这些都正常，就说明环境和 Biopython 安装成功，可以用来运行脚本了。

---

## 七、用 alias 简化日常激活步骤

每次登录都输入：

```bash
module add mambaforge
conda activate bookworm
```

会很烦，所以我们可以在 `~/.bashrc` 中写一个 alias。

### 1. 编辑 `~/.bashrc`

切换到 home 目录并用 nano 打开：

```bash
cd ~
nano ~/.bashrc
```

### 2. 在文件末尾添加 alias

在文件最后添加一行（可以空一行再写更清楚）：

```bash
alias pybook='module add mambaforge && conda activate bookworm'
```

意思是：以后执行 `pybook`，就相当于依次执行  
`module add mambaforge` 和 `conda activate bookworm`。

### 3. 保存并退出

在 nano 中：

1. `Ctrl + O`（字母 O）保存；
2. 回车确认文件名；
3. `Ctrl + X` 退出。

### 4. 让当前终端生效

```bash
source ~/.bashrc
```

或重新登录一次。

### 5. 测试 alias

```bash
pybook
```

如果成功，你应该看到提示符前出现 `(bookworm)`，说明环境已被激活。

---

## 八、日常使用示例

以后在交互式终端中，你只需要：

```bash
pybook                 # 加载 mambaforge + 激活 bookworm 环境
python your_script.py  # 运行脚本
```

例如：

```bash
pybook
python translate_extract.py
```

如果想确认 Biopython 是否还在：

```bash
pybook
python -c "import Bio; print(Bio.__version__)"
```

---

## 九、在 qsub 脚本中使用此环境（PBS 示例）

注意：alias 通常只对交互式 shell 有效，**PBS 脚本里不要依赖 alias**。  
在提交脚本中，应当显式写出加载模块与激活环境的命令。

示例：`run_translate_extract.sh`：

```bash
#!/bin/bash
#PBS -N translate_extract
#PBS -l select=1:ncpus=1:mem=4gb
#PBS -l walltime=02:00:00
#PBS -j oe

cd $PBS_O_WORKDIR

# 1. 加载 mambaforge 模块
module add mambaforge

# 2. 激活自己的环境
conda activate bookworm

# 3. 运行脚本
python translate_extract.py
```

提交任务：

```bash
qsub run_translate_extract.sh
```

---

## 十、常见小问题与快速检查

1. **又出现 `ModuleNotFoundError: No module named 'Bio'`？**
   - 检查是否执行了 `pybook` 或 `conda activate bookworm`；
   - 检查 `which python` 是否指向你的 home 目录中的环境；
   - 必要时再次执行：
     ```bash
     python -c "import Bio; print(Bio.__version__)"
     ```

2. **`EnvironmentNotWritableError` 再次出现？**
   - 说明你又不小心在 `/afs/.../mambaforge/...` 这种公共环境里装包；
   - 记住：只在 `~/.conda/envs/...` 下的环境里安装自己的包。

3. **忘了环境名？**
   ```bash
   conda env list
   ```

---

## 十一、总结（超简短记忆版）

```text
# 一次性（环境配置）：
module add mambaforge
mkdir -p ~/.conda/envs
conda config --add envs_dirs ~/.conda/envs
conda create -n bookworm python=3.11 biopython

# ~/.bashrc 里加：
alias pybook='module add mambaforge && conda activate bookworm'

# 以后每次使用：
pybook
python your_script.py
```

把这个文件当作“Metacentrum 上跑 Python + Biopython 的生存手册”收好，以后忘了就翻一眼就行啦 :)
