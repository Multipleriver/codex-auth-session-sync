# codex-auth-session-sync

在 Linux 上切换 **ChatGPT 账户登录**和 **API key 登录**时，让 Codex CLI 与 VS Code Codex 插件始终看到同一份本地历史会话。

## 为什么切换登录后会话会消失

Codex 的本地数据通常保存在：

```text
~/.codex/
├── config.toml
├── auth.json
├── state_*.sqlite
├── sessions/
└── archived_sessions/
```

两种登录方式原本就共用 `~/.codex`，不需要复制或迁移会话文件。

问题在于，每条会话都会记录创建时使用的 `model_provider`，例如：

```text
openai
codex
chatgpt
relay
```

Codex 获取会话列表时，可能只显示当前 provider 下的会话。

例如：

```text
历史会话：openai
当前配置：relay
```

此时历史会话仍在磁盘和数据库中，只是被列表过滤掉了。

provider id 可能因为以下原因变化：

* API 模式使用了自定义 provider；
* Codex 升级后默认 provider 发生变化；
* CLI 和 VS Code 插件使用了不同配置。

## 项目如何解决

本项目提供两个命令。

### `codex-auth-switch`

在切换登录方式时显式固定 `model_provider`，避免新会话继续分裂。

默认统一使用：

```toml
model_provider = "openai"
```

API 模式使用中转站时，只修改请求地址：

```toml
model_provider = "openai"
openai_base_url = "https://your-endpoint.example.com/v1"
```

共享会话只要求两种模式使用相同的 provider id，不要求必须使用 `openai`。

### `codex-session-doctor`

用于检查和修复已经分裂的会话池：

* 统计不同 provider 下的会话；
* 检查当前配置是否固定 provider；
* 将旧会话统一到同一个 provider；
* 写入前自动备份 SQLite 数据库。

默认只读，不会直接修改数据。

## provider 与上下文压缩

provider id 不决定请求发送到哪里，请求地址由 `base_url` 决定。

但 provider id 会影响 Codex 选择上下文压缩方式：

| provider id | 压缩方式                      |
| ----------- | ------------------------- |
| `openai`    | 可能调用 `/responses/compact` |
| 自定义 id      | 通常通过 `/responses` 生成摘要    |

部分中转站没有实现：

```text
/responses/compact
```

这种情况下可以使用自定义 provider：

```bash
codex-auth-switch api --provider relay
```

需要注意，两种登录模式仍应使用相同的 provider id，否则会话列表仍可能分裂。

## 安装

```bash
git clone https://github.com/Multipleriver/codex-auth-session-sync.git
cd codex-auth-session-sync

tests/run

mkdir -p ~/.local/bin

ln -s "$PWD/bin/codex-auth-switch" \
  ~/.local/bin/codex-auth-switch

ln -s "$PWD/bin/codex-session-doctor" \
  ~/.local/bin/codex-session-doctor
```

确保 `~/.local/bin` 已加入 `PATH`：

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## 配置

配置文件可选：

```text
~/.config/codex-auth-session-sync/config
```

示例：

```bash
mkdir -p ~/.config/codex-auth-session-sync

cat > ~/.config/codex-auth-session-sync/config <<'EOF'
api_base_url = "https://your-endpoint.example.com/v1"
provider_id = "openai"
normalize_sessions = true
EOF
```

配置项：

| 配置项                  | 作用                   |
| -------------------- | -------------------- |
| `api_base_url`       | API 模式使用的端点          |
| `provider_id`        | 两种登录模式统一使用的 provider |
| `normalize_sessions` | 切换后自动统一旧会话标签         |

中转站不支持 `/responses/compact` 时，可以改为：

```text
provider_id = "relay"
```

## 使用方法

先检查当前状态：

```bash
codex-session-doctor
```

输出 JSON：

```bash
codex-session-doctor --json
```

预览会话统一操作：

```bash
codex-session-doctor --normalize
```

确认后实际写入：

```bash
codex-session-doctor --normalize --apply
```

切换到 ChatGPT 账户登录：

```bash
codex-auth-switch chatgpt
```

切换到 API key 登录：

```bash
codex-auth-switch api
```

使用自定义 provider：

```bash
codex-auth-switch api --provider relay
```

切换后自动统一会话：

```bash
codex-auth-switch api --normalize-sessions
```

按会话 ID 直接恢复：

```bash
codex resume <session-id>
```

按 ID 恢复通常不受 provider 列表过滤影响。

## provider 优先级

provider id 按以下优先级确定：

```text
--provider
CODEX_PROVIDER_ID
配置文件中的 provider_id
默认值 openai
```

修改 provider 不会自动修改旧会话。

切换 provider 后，如果旧会话暂时不可见，需要执行：

```bash
codex-session-doctor --normalize --apply
```

## VS Code 插件需要重载

切换登录方式后，已启动的 Codex app-server 不会自动重新读取配置。

在 VS Code 中执行：

```text
Ctrl+Shift+P
Developer: Reload Window
```

## 使用限制

本项目只管理本地 `CODEX_HOME` 中的会话，不能：

* 同步 ChatGPT 网页端历史；
* 同步 Codex 云端任务；
* 同时保留两套登录凭据；
* 合并两个不同 `CODEX_HOME` 中的数据；
* 保证旧会话使用的模型在当前端点仍然可用。

CLI 和 VS Code 插件必须使用同一个 `CODEX_HOME`。

正确：

```text
CLI     → ~/.codex
插件    → ~/.codex
```

错误：

```text
CLI     → ~/.codex-api
插件    → ~/.codex-chatgpt
```

## 安全说明

切换登录方式失败时，工具会自动恢复原配置。

配置备份保存在：

```text
$CODEX_HOME/backups/auth-switch/
```

会话数据库备份保存在：

```text
$CODEX_HOME/backups/session-doctor/
```

执行写入前，建议停止正在生成回复的 Codex CLI 和 VS Code 插件任务。

不要手工：

```text
复制或合并 state_*.sqlite
移动 sessions/
为两种登录分别创建不同的 CODEX_HOME
```

会话不可见通常是 provider 标签和列表过滤造成的，不是会话文件位置造成的。

## 常见问题

### 切换后插件仍显示旧状态

重载 VS Code 窗口：

```text
Ctrl+Shift+P
Developer: Reload Window
```

### 列表中缺少部分会话

```bash
codex-session-doctor
codex-session-doctor --normalize
codex-session-doctor --normalize --apply
```

### 会话文件存在，但列表为空

检查登录状态和数据目录：

```bash
echo "$CODEX_HOME"
codex login status
codex-session-doctor
codex resume --all
```

### 中转站在上下文压缩时报错

错误与下面的接口有关时：

```text
/responses/compact
```

尝试使用自定义 provider：

```bash
codex-auth-switch api --provider relay
codex-session-doctor --normalize --apply
```

### 切换脚本报错退出

脚本会自动回滚，备份位于：

```text
$CODEX_HOME/backups/auth-switch/
```

如果出现：

```text
another switch is already running
```

请确认没有其他切换进程正在运行。

## 已验证环境

```text
Ubuntu 22.04
Linux 6.8
codex-cli 0.145.0
插件内置 CLI 0.146.0-alpha.3.1
VS Code 扩展 openai.chatgpt 26.721.41059
状态数据库 state_5.sqlite
```

脚本会自动选择 `CODEX_HOME` 中版本号最高的 `state_*.sqlite`。

## 当前未充分验证的部分

以下行为可能随 Codex 版本变化：

* 自定义 provider 是否可以直接配合 ChatGPT 账户登录；
* `openai` provider 与 `/responses/compact` 之间的具体判断逻辑；
* `threads.model_provider` 数据库字段是否会在未来版本中调整。

升级 Codex 后，建议先执行：

```bash
tests/run
codex-session-doctor
```

确认结果正常后，再执行写入操作。
