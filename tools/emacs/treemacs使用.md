# Treemacs 使用

## 安装

Treemacs 是第三方 Emacs 包，包名为 `treemacs`，可以用目录树浏览项目和打开文件。

启用 MELPA 后，运行 `M-x package-refresh-contents RET`，再用 `M-x package-install RET treemacs RET` 安装。

**MELPA** 可以理解成APT 中使用的安装源。

**快捷键都在Treemacs 侧边栏中使用.**

## 打开侧边栏

| 命令                     | 快捷键               | 操作                     |
|--------------------------|----------------------|--------------------------|
| `treemacs`               |                      | 显示或隐藏目录树         |
| `treemacs-select-window` |                      | 把焦点移到目录树         |

![Treemacs](images/treemacs-relationships.svg)

## 工作区（workspace）

一个 Treemacs 工作区可以包含多个项目目录。

| 命令                                | 快捷键      | 操作                             |
|-------------------------------------|-------------|----------------------------------|
| `treemacs-create-workspace`         | `C-c C-w a` | 输入名称并创建工作区             |
| `treemacs-remove-workspace`         | `C-c C-w d` | 选择并删除工作区                 |
| `treemacs-switch-workspace`         | `C-c C-w s` | 为当前 frame 选择工作区          |
| `treemacs-edit-workspaces`          | `C-c C-w e` | 查看和编辑所有工作区及其中的项目 |
| `treemacs-add-project-to-workspace` | `C-c C-p a` | 添加目录到当前工作区             |

如果希望两个 client 浏览不同项目，可以让第一个 frame 使用 `Default`，在第二个 frame 中创建并切换到另一个工作区，再把要浏览的项目目录加进去。

## 项目（project）

| 命令                                     | 快捷键      | 操作             |
|------------------------------------------|-------------|------------------|
| `treemacs-add-project-to-workspace`      | `C-c C-p a` | 添加项目到工作区 |
| `treemacs-remove-project-from-workspace` | `C-c C-p d` | 从工作区删除项目 |
| `treemacs`                               |             | 通过侧边栏查看项目 |

## 目录

| 命令                     | 快捷键               | 操作                     |
|--------------------------|----------------------|--------------------------|
| `treemacs-TAB-action`    | `TAB`                | 展开或折叠光标所在的目录 |
| `treemacs-RET-action`    | `RET`                | 打开选中的文件           |
| `treemacs-root-down`     | `M-L`（Alt+Shift+L） | 把选中的目录设为根目录   |
| `treemacs-root-up`       | `M-H`（Alt+Shift+H） | 把根目录切到上一级       |
