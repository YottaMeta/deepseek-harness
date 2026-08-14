# DeepSeek Harness（dsh）数据目录迁移与恢复指南

> 适用：Windows 10/11（64 位）
> 场景：重装系统 / 换电脑 / 磁盘空间调整 / 数据迁移
> 更新日期：2026-08-14

---

## 一、核心概念：dsh 的数据目录

dsh（DeepSeek Harness）把用户数据保存在**用户目录下的两个隐藏文件夹**里：

| 目录 | 默认位置 | 存放内容 | 作用 |
|------|---------|---------|------|
| **`.dsh`** | `C:\Users\<用户名>\.dsh` | 会话记录、配置、凭证（`.credentials.yaml`）、profiles、附件等 | **主数据根** |
| **`.agents`** | `C:\Users\<用户名>\.agents` | 技能（skills）、代理配置、agent 指令等 | **代理配置根** |

> 关键点：这两个目录的**实际位置由环境变量控制**，改环境变量即可"搬家"。

### 位置优先级（官方源码确认）

```
.dsh 位置：显式配置 > $DSH_HOME 环境变量 > 默认 ~/.dsh
.agents 位置：显式配置 > $DSH_AGENTS_HOME 环境变量 > 默认 ~/.agents
```

---

## 二、核心环境变量（迁移的关键）

| 环境变量 | 控制目录 | 示例值 |
|---------|---------|--------|
| `DSH_HOME` | `.dsh` 主数据目录 | `D:\DshData` |
| `DSH_AGENTS_HOME` | `.agents` 代理配置目录 | `D:\DshAgents` |

> ⚠️ **两个都要设置**！只改一个会导致数据分散在两处。

---

## 三、场景一：全新安装（重装系统后 / 新电脑）

目标：把数据目录定在**非系统盘**（如 D 盘），避免重装系统丢失数据。

### 步骤 1：设置环境变量（推荐图形界面）

1. 按 `Win` 键，搜索"**环境变量**"，打开"**编辑系统环境变量**"
2. 点右下角"**环境变量(N)**"按钮
3. 在"**用户变量**"区域，点"**新建**"，添加两个变量：

```
变量名: DSH_HOME
变量值: D:\DshData
```
```
变量名: DSH_AGENTS_HOME
变量值: D:\DshAgents
```

4. 一路"确定"保存

### 步骤 1（命令行方式）

```powershell
[System.Environment]::SetEnvironmentVariable("DSH_HOME", "D:\DshData", "User")
[System.Environment]::SetEnvironmentVariable("DSH_AGENTS_HOME", "D:\DshAgents", "User")
```

### 步骤 2：安装 dsh

```powershell
# 安装桌面版（或运行 dsh-desktop 安装包）
npm install -g @deepseek-ai/dsh
```

### 步骤 3：验证

```powershell
# 确认环境变量已保存
[System.Environment]::GetEnvironmentVariable("DSH_HOME", "User")
[System.Environment]::GetEnvironmentVariable("DSH_AGENTS_HOME", "User")

# 启动 dsh，确认目录被创建在目标位置
dsh --version
# 然后检查:
Test-Path D:\DshData
Test-Path D:\DshAgents
```

> 首次启动 dsh 时，会自动在 `D:\DshData` 和 `D:\DshAgents` 创建需要的子目录。

---

## 四、场景二：现有数据迁移（不重装系统）

目标：把已有的 `C:\Users\<用户名>\.dsh` 和 `.agents` 搬到 D 盘（或其他位置）。

### 完整迁移流程

```powershell
# ─────────────────────────────
# 第 1 步：完全退出 dsh
#   - 关闭 dsh-desktop 窗口
#   - 确认没有残留进程
# ─────────────────────────────
Get-Process | Where-Object { $_.ProcessName -match "dsh|node" } | Stop-Process -Force

# ─────────────────────────────
# 第 2 步：备份（强烈建议先备份再操作）
# ─────────────────────────────
Copy-Item "$env:USERPROFILE\.dsh" "D:\DshData_Backup_$(Get-Date -Format 'yyyyMMdd')" -Recurse -Force
Copy-Item "$env:USERPROFILE\.agents" "D:\DshAgents_Backup_$(Get-Date -Format 'yyyyMMdd')" -Recurse -Force
Write-Host "备份完成" -ForegroundColor Green

# ─────────────────────────────
# 第 3 步：复制数据到新位置
# ─────────────────────────────
Copy-Item "$env:USERPROFILE\.dsh\*" "D:\DshData" -Recurse -Force
Copy-Item "$env:USERPROFILE\.agents\*" "D:\DshAgents" -Recurse -Force
Write-Host "数据复制完成" -ForegroundColor Green

# ─────────────────────────────
# 第 4 步：设置环境变量指向新位置
# ─────────────────────────────
[System.Environment]::SetEnvironmentVariable("DSH_HOME", "D:\DshData", "User")
[System.Environment]::SetEnvironmentVariable("DSH_AGENTS_HOME", "D:\DshAgents", "User")
Write-Host "环境变量已设置" -ForegroundColor Green

# ─────────────────────────────
# 第 5 步：验证
# ─────────────────────────────
# 打开新的 PowerShell（或重启电脑）后：
echo $env:DSH_HOME
echo $env:DSH_AGENTS_HOME
dsh --version
```

### 验证数据是否正常

启动 dsh 后，检查关键内容：

```powershell
# 凭证（若之前配置过 API Key）
Test-Path "D:\DshData\.credentials.yaml"

# 会话历史
Get-ChildItem "D:\DshData" -Directory

# 技能
Get-ChildItem "D:\DshAgents\skills" -ErrorAction SilentlyContinue
```

### 确认无误后，清理旧目录（可选）

```powershell
# 确认新位置一切正常后再删旧目录（或保留备份一段时间）
# Remove-Item "$env:USERPROFILE\.dsh" -Recurse -Force
# Remove-Item "$env:USERPROFILE\.agents" -Recurse -Force
```

> ⚠️ 强烈建议：先保留旧目录和备份 1~2 周，确认新位置完全正常后再清理。

---

## 五、场景三：重装系统后的数据恢复

前提：数据目录在**非系统盘**（D 盘），重装系统后 D 盘数据保留。

### 恢复步骤

```powershell
# ─────────────────────────────
# 第 1 步：重装系统后，先设置环境变量（指向 D 盘数据）
# ─────────────────────────────
[System.Environment]::SetEnvironmentVariable("DSH_HOME", "D:\DshData", "User")
[System.Environment]::SetEnvironmentVariable("DSH_AGENTS_HOME", "D:\DshAgents", "User")

# ─────────────────────────────
# 第 2 步：安装 dsh（或桌面版）
# ─────────────────────────────
npm install -g @deepseek-ai/dsh

# ─────────────────────────────
# 第 3 步：验证数据是否被识别
# ─────────────────────────────
dsh --version
Test-Path "D:\DshData\.credentials.yaml"   # 应返回 True（若之前有凭证）
Test-Path "D:\DshAgents"                   # 应返回 True
```

> 只要环境变量一致，重装系统后 dsh 会直接使用 D 盘已有的数据，无需重新配置。

---

## 六、推荐的最佳实践

### 方案 A：数据放 D 盘（推荐）

```
C:\ 系统盘（Windows 系统）
D:\
├── DshData\        ← DSH_HOME
└── DshAgents\      ← DSH_AGENTS_HOME
```

- ✅ 重装系统不丢数据
- ✅ 磁盘空间充足
- ✅ 备份 = 直接复制这两个文件夹

### 方案 B：统一数据目录（一个根目录下两个子目录）

```
D:\Dsh\
├── data\           ← DSH_HOME
└── agents\         ← DSH_AGENTS_HOME
```

```powershell
[System.Environment]::SetEnvironmentVariable("DSH_HOME", "D:\Dsh\data", "User")
[System.Environment]::SetEnvironmentVariable("DSH_AGENTS_HOME", "D:\Dsh\agents", "User")
```

---

## 七、备份与恢复（定期维护）

### 一键备份脚本（可保存为 `backup-dsh.ps1` 定期运行）

```powershell
$backupRoot = "D:\DshBackup"
$stamp = Get-Date -Format 'yyyyMMdd_HHmm'
New-Item -ItemType Directory -Force -Path $backupRoot | Out-Null

# 读取当前配置的目录（若未设置则用默认）
$dshHome = $env:DSH_HOME
if (-not $dshHome) { $dshHome = "$env:USERPROFILE\.dsh" }
$agentsHome = $env:DSH_AGENTS_HOME
if (-not $agentsHome) { $agentsHome = "$env:USERPROFILE\.agents" }

Copy-Item $dshHome "$backupRoot\dsh_$stamp" -Recurse -Force
Copy-Item $agentsHome "$backupRoot\agents_$stamp" -Recurse -Force

Write-Host "备份完成: $backupRoot" -ForegroundColor Green
```

### 恢复备份

```powershell
# 关闭 dsh 后
Copy-Item "D:\DshBackup\dsh_20260814_1000\*" "D:\DshData" -Recurse -Force
Copy-Item "D:\DshBackup\agents_20260814_1000\*" "D:\DshAgents" -Recurse -Force
```

---

## 八、常见问题（FAQ）

### Q1：我只设置了 DSH_HOME，没设置 DSH_AGENTS_HOME，会有问题吗？
会。`.agents` 仍会留在 `C:\Users\<用户名>\.agents`，导致数据分散。
**两个变量要一起设置**。

### Q2：改了环境变量后 dsh 还是用旧目录？
环境变量修改后，**已运行的进程**不会立即生效。请：
1. 完全关闭 dsh（包括任务栏残留）
2. 重新打开（或重启电脑一次）

### Q3：数据在系统盘，怎么判断迁移是否完整？
检查旧目录里有什么内容，确保全部复制：

```powershell
# 旧目录内容（迁移前记录）
Get-ChildItem "$env:USERPROFILE\.dsh" -Force
Get-ChildItem "$env:USERPROFILE\.agents" -Force

# 新目录内容（迁移后对比）
Get-ChildItem "D:\DshData" -Force
Get-ChildItem "D:\DshAgents" -Force
```

### Q4：迁移后某些功能（如技能）不见了？
多半是 `.agents` 没迁移或环境变量没配对。确认：
1. `DSH_AGENTS_HOME` 指向了包含 `skills` 子目录的路径
2. 重启 dsh

### Q5：可以只迁移 .dsh，不迁移 .agents 吗？
技术上可以（单独设置 `DSH_HOME`），但推荐两个一起迁，
保证数据完整统一。

### Q6：桌面版（dsh-desktop）的数据也在这两个目录吗？
是的。桌面版只是 dsh 的壳，数据读写完全由 dsh 引擎负责，
位置同样受 `DSH_HOME` / `DSH_AGENTS_HOME` 控制。

---

## 九、速查表

| 操作 | 命令 |
|------|------|
| 查看当前 DSH_HOME | `echo $env:DSH_HOME` |
| 查看当前 DSH_AGENTS_HOME | `echo $env:DSH_AGENTS_HOME` |
| 设置 DSH_HOME | `[System.Environment]::SetEnvironmentVariable("DSH_HOME","D:\DshData","User")` |
| 设置 DSH_AGENTS_HOME | `[System.Environment]::SetEnvironmentVariable("DSH_AGENTS_HOME","D:\DshAgents","User")` |
| 备份数据 | 复制 `DshData` + `DshAgents` 两个文件夹 |
| 恢复数据 | 复制回对应目录 + 确认环境变量 |

---

*文档维护：dsh-desktop 项目。*
