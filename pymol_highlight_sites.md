# PyMOL 分子注释上色教程 / Annotating and Coloring Molecular Sites in PyMOL

在 PyMOL 中标记 PSS（正选择位点 / positively selected sites, PSS）和 FS（功能位点 / functional sites, FS）并进行上色，以及筛选特定距离内的残基。
This guide covers how to label and color PSS (positively selected sites) and FS (functional sites) in PyMOL, and how to select residues within a specified distance threshold.

---

## 一、基础上色设置 / Basic Coloring Setup

```pymol
# 背景设为白色 / Set background to white
bg_color white

# 清除所有旧的显示形式，从干净的画布开始 / Hide all existing representations for a clean slate
hide everything, all

# 整体显示为卡通模型，基础色设为中灰色 / Show all as cartoon, colored mid-grey as a neutral base
show cartoon, all
color grey70, all

# PSS 位点：蓝色球状模型（突出显示）/ PSS sites: blue spheres (highlighted)
show spheres, PSS
color blue, PSS

# FS 位点：深灰色球状模型 / FS sites: dark-grey spheres
show spheres, FS
color grey30, FS

# 自动缩放视角，包含所有可见原子 / Auto-fit the view to all visible atoms
zoom vis
```

**各命令说明 / Command notes:**

- `hide everything, all`：清除旧的棍状、线状等模型，确保干净起点
- `show cartoon, all` + `color grey70, all`：卡通模型最适合展示 α-螺旋和 β-折叠；`grey70` 是中灰色，作为背景不抢眼
- PSS 用蓝色球状，在灰色背景下非常突出
- FS 用深灰色（`grey30`）球状，区别于背景但不抢主角
- `zoom vis`：自动调整视角，所有可见部分充满屏幕

- `hide everything, all`: Clears sticks, lines, and other representations for a clean starting point
- `show cartoon, all` + `color grey70, all`: Cartoon is ideal for showing α-helices and β-sheets; `grey70` is a neutral background that doesn't compete with highlighted sites
- PSS sites in blue spheres stand out clearly against the grey background
- FS sites in `grey30` spheres are distinguishable from the background but do not overshadow the PSS
- `zoom vis`: Automatically adjusts the camera so all visible atoms fill the screen

微调大小 / Fine-tune sizes:
```pymol
set sphere_scale, 0.5   # 调整球的大小 / Adjust sphere radius
set dot_radius, 0.3     # 调整点的半径（如果用 dots 显示）/ Adjust dot radius (if using dot representation)
```

---

## 二、筛选与 FS 距离 5 Å 以内的 PSS 残基 / Select PSS Residues Within 5 Å of FS

```pymol
# 步骤 1：找到符合距离条件的 CA 原子 / Step 1: Find CA atoms within the distance cutoff
select interface_CAs_only, (PSS within 5 of FS) and name CA

# 步骤 2：提取残基编号和名称（结果打印在命令行窗口）/ Step 2: Extract residue numbers and names (printed to the command log)
residue_info = []
iterate interface_CAs_only, residue_info.append((resi, resn))
print("界面残基 (编号, 名称) / Interface residues (number, name):")
print(residue_info)

# 步骤 3：扩展到完整残基（包含所有原子，方便统一上色）/ Step 3: Expand to full residues (all atoms) for consistent coloring
select final_interface_residues, byres interface_CAs_only

# 步骤 4：删除临时选择集，保持工作区整洁 / Step 4: Delete the temporary selection to keep the workspace tidy
delete interface_CAs_only

# 步骤 5：高亮显示界面残基 / Step 5: Highlight the interface residues
show spheres, final_interface_residues
color brightorange, final_interface_residues
```

**逻辑说明 / Logic notes:**

- 先用 `name CA` 精确定位每个残基的 α 碳，避免重复计数（一个残基只有一个 CA）
- `iterate` 把残基信息存入 Python 列表，可在后续脚本中直接使用
- `byres` 从 CA 原子扩展到整个残基的所有原子，确保上色统一
- 删除临时选择集 `interface_CAs_only`，右侧面板只保留最终结果

- Using `name CA` pins down exactly one atom per residue — the α-carbon — avoiding duplicate counts
- `iterate` stores residue data into a Python list for use in downstream scripting
- `byres` expands the CA-based selection to all atoms in each residue, ensuring uniform coloring
- Deleting the temporary `interface_CAs_only` selection keeps the object panel clean

---

## 三、导出高质量图片 / Export a High-Quality Image

```pymol
png <gene>_<species>_annotated.png, width=2800, height=2000, dpi=300, ray=1
```

- `ray=1`：开启光线追踪，图片质量明显更好，但渲染较慢 / Enables ray tracing for noticeably better image quality, at the cost of longer render time
- 分辨率 2800×2000 @ 300 dpi，适合论文插图 / Resolution 2800×2000 at 300 dpi is appropriate for publication figures

---

## 四、完整工作流程 / Complete Workflow

1. 在 PyMOL 中加载结构文件，预先定义好 `PSS` 和 `FS` 选择集
2. 运行第一节的基础上色命令，检查整体视图
3. 运行第二节的距离筛选，获取 `final_interface_residues`
4. 根据需要调整球的大小和颜色
5. 用第三节命令导出图片

1. Load the structure in PyMOL and pre-define the `PSS` and `FS` selections
2. Run the basic coloring commands from Section 1 and inspect the overall view
3. Run the distance-based selection from Section 2 to obtain `final_interface_residues`
4. Adjust sphere sizes and colors as needed
5. Export the image using the command in Section 3
