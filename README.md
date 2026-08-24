# Sol Workflow Skills for Codex v02

两个全局、仅显式调用的 Codex Skills：

- `@sol-only`（ChatGPT desktop）/ `$sol-only`（Codex CLI、IDE）：项目工作全部留在 GPT-5.6 Sol 主线程。
- `@sol-luna-workflow`（ChatGPT desktop）/ `$sol-luna-workflow`（Codex CLI、IDE）：实质性任务由 Sol 规划，交给一个明确配置为 GPT-5.6 Luna Max 的内置 `worker`，再由 Sol 复核。

每次显式调用都会先使用 Codex 自带的文件能力更新或创建项目指令文件。Skill 运行时不依赖 Python、Node.js、Git 或额外 custom agent，也不修改任何 `config.toml`。

## 前提

- 当前主线程能够使用 GPT-5.6 Sol。
- `sol-luna-workflow` 还要求账户和当前 Codex 客户端能够启动 GPT-5.6 Luna 子代理。
- 当前项目必须允许 Codex写入项目指令文件；只读权限下会安全停止。

Skill 不会自行切换主线程模型。请在界面或启动器中选择 GPT-5.6 Sol；如果运行时无法确认，Skill 会停止而不是静默换用其他模型。

## 安装

先克隆仓库：

```bash
git clone https://github.com/qyy3369-hue/sol-workflow-skills.git
cd sol-workflow-skills
```

### macOS / Linux

```bash
./install.sh
```

### Windows PowerShell

```powershell
powershell -NoProfile -File .\install.ps1
```

默认安装到官方个人 Skill 目录：

- macOS / Linux：`$HOME/.agents/skills`
- Windows：`%USERPROFILE%\.agents\skills`

安装器不修改 Codex 配置。若目标已有不同内容，安装会停止；审核后可用 `--force`（Shell）或 `-Force`（PowerShell）进行可恢复替换，原目录会被移到用户目录下的 `skill-backups`，不会直接删除。

旧版 Codex 若仍要求 `${CODEX_HOME:-$HOME/.codex}/skills`，可显式使用兼容模式：

```bash
./install.sh --legacy
```

```powershell
powershell -NoProfile -File .\install.ps1 -Legacy
```

不要同时安装官方路径与 legacy 路径，否则同名 Skill 可能重复出现在选择器中。新安装后若 Skill 没有立即出现，请重启 Codex。

## 使用

```text
@sol-only
```

```text
@sol-luna-workflow
```

Codex CLI 或 IDE 中使用 `$sol-only`、`$sol-luna-workflow`。

两种模式使用同一个托管区块：

```text
<!-- codex-execution-mode:start -->
...
<!-- codex-execution-mode:end -->
```

重复调用保持幂等；调用另一模式会替换该区块，不会堆积冲突规则。若只有 `CLAUDE.md`、`GEMINI.md` 等非 Codex 通用指令文件，Skill 会保留并更新它，同时创建最小 `AGENTS.md`，确保 Codex 后续会话能加载模式。

## 卸载

```bash
./uninstall.sh
```

```powershell
powershell -NoProfile -File .\uninstall.ps1
```

legacy 安装对应使用 `--legacy` 或 `-Legacy`。卸载器只移动仍与本包完全一致的 Skill；有用户改动、额外文件或缺少归属标记时会跳过。被卸载内容进入用户目录下的 `skill-backups`，可恢复。

## 维护者验证

运行时无 Python 依赖。仓库测试使用 Python 标准库：

```bash
python3 tests/test_package_contract.py
python3 /path/to/skill-creator/scripts/quick_validate.py skills/sol-only
python3 /path/to/skill-creator/scripts/quick_validate.py skills/sol-luna-workflow
```

仓库包含 GitHub Actions 三平台验证：Ubuntu 与 macOS 运行包合同和 Shell 安装器测试，Windows 运行原生 PowerShell 安装、保守卸载及 legacy 路径测试。
