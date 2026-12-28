# agent-shell 使用

`agent-shell` 在 Emacs 缓冲区里显示 Agent 会话，可以提交任务、查看回复和处理权限请求。下面以 Codex 为例。

## 安装

### 安装 Emacs 插件

需要 Emacs 29.1 或更新版本。使用 `package.el` 时，先启用 MELPA。已有 MELPA 配置可直接执行后面的安装命令。
尚未启用时，把下面两行加到 Emacs 初始化文件并求值，或者重启 Emacs。

```emacs-lisp
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)
```

在 Emacs 里依次运行 `M-x package-refresh-contents RET` 和 `M-x package-install RET agent-shell RET`。

### 安装 Codex 适配器

在终端运行以下命令，需要先安装 Node.js 和 npm。

```bash
npm install -g @agentclientprotocol/codex-acp
codex-acp --version
```

在 Emacs 里运行 `M-: (executable-find "codex-acp") RET`，返回可执行文件路径表示 Emacs 能找到它。
如果终端能运行 `codex-acp`，Emacs 却返回 `nil`，先在终端用 `command -v codex-acp` 找到安装目录。
将该目录加入启动 Emacs 的环境的 `PATH`，再重启 Emacs。如果使用 `emacsclient`，需要重启它连接的 Emacs 服务。

## 使用

### 启动会话

1. 在 Emacs 中打开项目里的文件，运行 `M-x agent-shell RET`，选择 `Codex`。
2. 如果出现认证提示，按提示在浏览器中登录 ChatGPT，再回到会话。
3. 在缓冲区底部输入任务，例如「看一下这个项目，告诉我怎么运行测试」，按 `RET` 发送。
4. 在同一个缓冲区查看回复。出现权限请求时，先阅读请求内容，再选择允许或拒绝。

再次运行 `M-x agent-shell` 可以复用已有会话。要另开会话，用 `C-u M-x agent-shell`。
也可以用 `M-x agent-shell-openai-start-codex` 直接启动 Codex。

### 看懂会话缓冲区

在 Emacs 的分栏布局里，窗口标题类似 `Codex @ 项目名` 的区域是 `agent-shell` 会话缓冲区。
如果同时打开了 Treemacs 或文档大纲，先点击 Codex 窗口，再操作会话。

| 界面位置 | 显示内容与操作 |
|----------|----------------|
| 顶栏 | 显示 Agent、当前模型、推理强度和权限模式。下一行显示项目名 |
| 启动信息 | `Starting agent` 前的 `✓` 表示启动完成。上方的 `NEWS` 是插件更新信息 |
| 折叠区 | 在 `Available models`、`Available modes` 等标题上按 `RET`，或点击标题旁的小三角，展开或折叠详情 |
| 输入区 | 在 `Me` 下方的 `❯` 后面输入任务，再按 `RET` 发送。滚到上方后可用 `M->` 回到底部 |

要查看 Codex 支持的斜杠命令，展开 `Available /commands`，再到输入区输入需要的命令。
`RET` 在折叠标题上用于展开，在输入区用于提交任务。

如果输入区里已经出现 `path/to/file.md:10-12` 一类的链接，那是插件带入的文件和行号。
从文件缓冲区启动或切回会话时，插件可以把选区或光标所在行作为上下文插入到提示词中。
可以保留这段内容并在提示符后补写任务，也可以在发送前删掉。
要手动带入一段代码，在项目文件中选中文本并运行 `M-x agent-shell-send-region`。

### 切换权限模式

如果顶栏显示 `Full access`，当前会话可以访问网络和项目目录之外的文件，执行工具时也不会弹出审批请求。
在会话缓冲区按 `C-c RET` 可以切换权限。只想先浏览项目时，可选 `Read-only`。
需要修改项目文件时，可选 `Workspace access`，写入工作区之外或访问网络时会请求批准。

### 常用操作

以下快捷键适用于默认的会话缓冲区。

| 命令                                   | 快捷键    | 操作                               |
|----------------------------------------|-----------|------------------------------------|
| `agent-shell-submit`                   | `RET`     | 发送提示词                         |
| `agent-shell-interrupt`                | `C-c C-c` | 中断正在执行的任务                 |
| `agent-shell-other-buffer`             | `C-c C-o` | 在会话缓冲区与独立交互视图之间切换 |
| `agent-shell-set-session-model`        | `C-c C-v` | 在 Agent 提供的模型中选择          |
| `agent-shell-set-session-thought-level` | `C-c C-t` | 选择推理强度                       |
| `agent-shell-set-session-mode`         | `C-c RET` | 在 Agent 提供的会话模式中选择      |
| `agent-shell-switch-buffer`            |           | 选择并切换到另一个会话缓冲区       |

### 将 Codex 设为默认 Agent

把以下配置加到 Emacs 初始化文件。之后运行 `M-x agent-shell` 会直接使用 Codex。

```emacs-lisp
(setq agent-shell-preferred-agent-config 'codex)
```

要使用其他 Agent，可以从 [agent-shell 项目主页](https://github.com/xenodium/agent-shell) 查看支持列表和对应的安装步骤。
