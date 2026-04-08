# 在 Metacentrum 上配置 Python + Biopython 环境（含 alias）/ Setting Up a Personal Python + Biopython Environment on Metacentrum (with alias)

> 适用于：Metacentrum / mambaforge / conda 环境  
> 目标：在自己的 home 目录下建立可写的 Python 环境，安装 Biopython，并用 alias 简化激活步骤。

> Applies to: Metacentrum / mambaforge / conda environments  
> Goal: Set up a writable Python environment in your home directory, install Biopython, and simplify activation with an alias.

---

## 一、基本概念 / Basic Concepts

在 Metacentrum 上：

- `/afs/ics.muni.cz/software/mambaforge/22.9.0-3` 及其下的环境是**公共环境**，普通用户**没有写权限**，不能 `conda install`。
- 自己的环境应该建在 **home 目录** 下（例如 `~/.conda/envs/...`），这样才能自由安装包。

我们要做的就是：

1. 让 conda 知道可以在 `~/.conda/envs` 存放环境；
2. 创建自己的环境（如 `bookworm`）并安装 Biopython；
3. 写一个 alias，日常一条命令就能进入这个环境。

On Metacentrum:

- `/afs/ics.muni.cz/software/mambaforge/22.9.0-3` and its sub-environments are **shared system environments** — regular users have **no write permission** and cannot run `conda install` there.
- Your own environments should live under your **home directory** (e.g., `~/.conda/envs/...`), where you have full write access.

What we need to do:

1. Tell conda it can store environments in `~/.conda/envs`;
2. Create your own environment (e.g., `bookworm`) and install Biopython;
3. Write an alias so a single command activates the environment on every login.

---

## 二、准备工作：加载 mambaforge 模块 / Prerequisites: Load the mambaforge Module

登录到 Metacentrum 计算节点后，先加载 mambaforge：
After logging into a Metacentrum node, load mambaforge first:

```bash
module add mambaforge
```

确认 `conda` 命令可用：
Verify that `conda` is available:

```bash
conda --version
```

---

## 三、检查当前已有环境（可选）/ Check Existing Environments (Optional)

查看当前所有可见的 conda 环境：
List all currently visible conda environments:

```bash
conda env list
# 或 / or
conda info --envs
```

你会看到很多类似：
You will see output similar to:

```text
base                  *  /afs/ics.muni.cz/software/mambaforge/22.9.0-3
AmberTools22             /afs/ics.muni.cz/software/mambaforge/22.9.0-3/envs/AmberTools22
...
```

这些大多是**公共环境**，路径在 `/afs/...` 下，**不能往里面装包**。  
我们会另外在 `~/.conda/envs` 下建自己的环境。

These are mostly **shared environments** under `/afs/...` — **you cannot install packages into them**.  
We will instead create our own environment under `~/.conda/envs`.

---

## 四、设置环境目录到自己的 home 下 / Configure the Environment Directory in Your Home

### 1. 创建本地 env 目录 / Create a local envs directory

```bash
mkdir -p ~/.conda/envs
```

### 2. 告诉 conda 这里也是 envs 目录 / Register this directory with conda

```bash
conda config --add envs_dirs ~/.conda/envs
```

查看一下设置是否生效：
Verify the setting took effect:

```bash
conda config --show envs_dirs
```

理想输出中应该包含类似：
The output should include something like:

```text
envs_dirs:
  - /home/你的用户名/.conda/envs
  - /afs/ics.muni.cz/software/mambaforge/22.9.0-3/envs
```

---

## 五、创建自己的 Python + Biopython 环境 / Create Your Own Python + Biopython Environment

下面以环境名 `bookworm` 为例（可以换成你喜欢的名字）。
The examples below use `bookworm` as the environment name — feel free to choose a different name.

### 1. 创建环境时直接安装 Biopython / Create the environment and install Biopython in one step

推荐一次性创建并安装 Biopython，例如：
The recommended approach is to create the environment and install Biopython together:

```bash
conda create -n bookworm python=3.11 biopython
```

如果指定 `python=3.11` 有问题，也可以让 conda 自选版本：
If pinning `python=3.11` causes a conflict, let conda choose a compatible version:

```bash
conda create -n bookworm biopython
```

这一步完成后，环境应当位于：
After this step, the environment should be located at:

```text
/home/你的用户名/.conda/envs/bookworm
```

这是你自己的目录，有写权限。
This is your own directory and you have full write access to it.

---

## 六、激活环境并测试 Biopython / Activate the Environment and Test Biopython

### 1. 激活环境 / Activate the environment

```bash
module add mambaforge      # 如果登录后还没加过 / if not already loaded
conda activate bookworm
```

注意：提示符前面应该变成类似：
Your shell prompt should change to something like:

```text
(bookworm) taoli_0413@skirit:~$
```

### 2. 检查 Python 和 Biopython / Verify Python and Biopython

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

Expected output:
- `python -V` prints something like `Python 3.11.x`
- `which python` points into your home directory, e.g.:
  ```text
  /home/taoli_0413/.conda/envs/bookworm/bin/python
  ```
- `python -c "import Bio; ..."` runs without error and prints the Biopython version

如果这些都正常，就说明环境和 Biopython 安装成功，可以用来运行脚本了。
If all of the above look correct, your environment is ready and you can start running scripts.

---

## 七、用 alias 简化日常激活步骤 / Simplify Daily Activation with an Alias

每次登录都输入以下命令会很烦：
Typing the following on every login gets tedious:

```bash
module add mambaforge
conda activate bookworm
```

所以我们可以在 `~/.bashrc` 中写一个 alias。
So we add an alias to `~/.bashrc` to do it in one command.

### 1. 编辑 `~/.bashrc` / Edit `~/.bashrc`

切换到 home 目录并用 nano 打开：
Navigate to your home directory and open the file with nano:

```bash
cd ~
nano ~/.bashrc
```

### 2. 在文件末尾添加 alias / Add the alias at the end of the file

在文件最后添加一行（可以空一行再写更清楚）：
Append the following line at the very end (leave a blank line before it for readability):

```bash
alias pybook='module add mambaforge && conda activate bookworm'
```

意思是：以后执行 `pybook`，就相当于依次执行 `module add mambaforge` 和 `conda activate bookworm`。
This means: running `pybook` is equivalent to running `module add mambaforge` followed by `conda activate bookworm`.

### 3. 保存并退出 / Save and exit

在 nano 中：
In nano:

1. `Ctrl + O`（字母 O）保存；/ `Ctrl + O` to save;
2. 回车确认文件名；/ press Enter to confirm the filename;
3. `Ctrl + X` 退出。/ `Ctrl + X` to exit.

### 4. 让当前终端生效 / Reload the configuration in the current shell

```bash
source ~/.bashrc
```

或重新登录一次。
Or simply log out and back in.

### 5. 测试 alias / Test the alias

```bash
pybook
```

如果成功，你应该看到提示符前出现 `(bookworm)`，说明环境已被激活。
If it works, your prompt will show `(bookworm)`, indicating the environment is active.

---

## 八、日常使用示例 / Everyday Usage

以后在交互式终端中，你只需要：
In your day-to-day interactive sessions, all you need is:

```bash
pybook                 # 加载 mambaforge + 激活 bookworm 环境 / load mambaforge + activate bookworm
python your_script.py  # 运行脚本 / run your script
```

例如：
For example:

```bash
pybook
python translate_extract.py
```

如果想确认 Biopython 是否还在：
To double-check that Biopython is still installed:

```bash
pybook
python -c "import Bio; print(Bio.__version__)"
```

---

## 九、在 qsub 脚本中使用此环境（PBS 示例）/ Using This Environment in a qsub Script (PBS Example)

注意：alias 通常只对交互式 shell 有效，**PBS 脚本里不要依赖 alias**。  
在提交脚本中，应当显式写出加载模块与激活环境的命令。

Note: aliases only work in interactive shells — **do not rely on aliases in PBS scripts**.  
Always write the module load and conda activate commands explicitly in your submission script.

示例：`run_translate_extract.sh`：
Example: `run_translate_extract.sh`:

```bash
#!/bin/bash
#PBS -N translate_extract
#PBS -l select=1:ncpus=1:mem=4gb
#PBS -l walltime=02:00:00
#PBS -j oe

cd $PBS_O_WORKDIR

# 1. 加载 mambaforge 模块 / Load the mambaforge module
module add mambaforge

# 2. 激活自己的环境 / Activate your environment
conda activate bookworm

# 3. 运行脚本 / Run the script
python translate_extract.py
```

提交任务：
Submit the job:

```bash
qsub run_translate_extract.sh
```

---

## 十、常见小问题与快速检查 / Common Issues and Quick Fixes

1. **又出现 `ModuleNotFoundError: No module named 'Bio'`？/ `ModuleNotFoundError: No module named 'Bio'` again?**

   - 检查是否执行了 `pybook` 或 `conda activate bookworm`；
   - 检查 `which python` 是否指向你的 home 目录中的环境；
   - 必要时再次执行：
     ```bash
     python -c "import Bio; print(Bio.__version__)"
     ```

   - Check whether you ran `pybook` or `conda activate bookworm`;
   - Verify that `which python` points into your home directory environment;
   - If needed, run:
     ```bash
     python -c "import Bio; print(Bio.__version__)"
     ```

2. **`EnvironmentNotWritableError` 再次出现？/ `EnvironmentNotWritableError` again?**

   - 说明你又不小心在 `/afs/.../mambaforge/...` 这种公共环境里装包；
   - 记住：只在 `~/.conda/envs/...` 下的环境里安装自己的包。

   - You accidentally tried to install into a shared environment under `/afs/...`;
   - Remember: only install packages into environments under `~/.conda/envs/...`.

3. **忘了环境名？/ Forgot the environment name?**
   ```bash
   conda env list
   ```

---

## 十一、总结（超简短记忆版）/ Summary (Quick-Reference Cheatsheet)

```text
# 一次性（环境配置）/ One-time setup:
module add mambaforge
mkdir -p ~/.conda/envs
conda config --add envs_dirs ~/.conda/envs
conda create -n bookworm python=3.11 biopython

# ~/.bashrc 里加 / Add to ~/.bashrc:
alias pybook='module add mambaforge && conda activate bookworm'

# 以后每次使用 / Daily use:
pybook
python your_script.py
```

把这个文件当作"Metacentrum 上跑 Python + Biopython 的生存手册"收好，以后忘了就翻一眼就行啦 :)
Keep this file as your survival guide for running Python + Biopython on Metacentrum — a quick glance is all you need when memory fails.
