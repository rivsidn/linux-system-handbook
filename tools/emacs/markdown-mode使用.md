
## 启用模式

| 命令            | 快捷键 | 操作                                 |
|-----------------|--------|--------------------------------------|
| `markdown-mode` |        | 当前 buffer 切换到 `markdown-mode`   |
| `gfm-mode`      |        | 切换到 GitHub Flavored Markdown 模式 |


## 文档结构

| 命令                                   | 快捷键                | 操作                    |
|----------------------------------------|-----------------------|-------------------------|
| `markdown-cycle`                       | `TAB`                 | 折叠或展开当前标题      |
| `markdown-shifttab`                    | `S-TAB` / `<backtab>` | 全文按层级循环折叠/展开 |
| `markdown-outline-next`                | `C-c C-n`             | 跳到下一个标题或列表项  |
| `markdown-outline-previous`            | `C-c C-p`             | 跳到上一个标题或列表项  |
| `markdown-outline-next-same-level`     | `C-c C-f`             | 跳到下一个同级标题      |
| `markdown-outline-previous-same-level` | `C-c C-b`             | 跳到上一个同级标题      |
| `markdown-outline-up`                  | `C-c C-u`             | 跳到上一级标题          |
| `markdown-mark-subtree`                | `C-c C-M-h`           | 选中当前子树            |
| `markdown-narrow-to-subtree`           | `C-x n s`             | 只查看当前子树          |
| `imenu`                                |                       | 按标题索引跳转          |


## 标题与样式

先按 `C-c C-s`，再按下表中的第二个按键：

| 命令                             | 快捷键 | 操作               |
|----------------------------------|--------|--------------------|
| `markdown-insert-header-dwim`    | `h`    | 智能插入标题       |
| `markdown-insert-header-atx-1`   | `1`    | 插入 1 级 ATX 标题 |
| `markdown-insert-header-atx-2`   | `2`    | 插入 2 级 ATX 标题 |
| `markdown-insert-header-atx-3`   | `3`    | 插入 3 级 ATX 标题 |
| `markdown-insert-header-atx-4`   | `4`    | 插入 4 级 ATX 标题 |
| `markdown-insert-header-atx-5`   | `5`    | 插入 5 级 ATX 标题 |
| `markdown-insert-header-atx-6`   | `6`    | 插入 6 级 ATX 标题 |
| `markdown-insert-bold`           | `b`    | 加粗               |
| `markdown-insert-italic`         | `i`    | 斜体               |
| `markdown-insert-strike-through` | `s`    | 删除线             |
| `markdown-insert-code`           | `c`    | 行内代码           |
| `markdown-insert-gfm-code-block` | `C`    | GFM 代码块         |
| `markdown-insert-link`           | `l`    | 插入链接           |
| `markdown-insert-blockquote`     | `q`    | 插入引用块         |
| `markdown-insert-table`          | `t`    | 插入表格           |
| `markdown-insert-gfm-checkbox`   | `[`    | 插入 GFM checkbox  |
| `markdown-insert-hr`             | `-`    | 插入分隔线         |


## 链接与跳转

| 命令                             | 快捷键    | 操作           |
|----------------------------------|-----------|----------------|
| `markdown-insert-link`           | `C-c C-l` | 插入链接       |
| `markdown-insert-image`          | `C-c C-i` | 插入图片       |
| `markdown-follow-thing-at-point` | `C-c C-o` | 打开光标处链接 |
| `markdown-next-link`             | `M-n`     | 跳到下一个链接 |
| `markdown-previous-link`         | `M-p`     | 跳到上一个链接 |

目录文档中的常见工作流：

1. 在 Markdown 目录文件中，把光标放到某个链接上。
2. 按 `C-c C-o` 打开对应的本地 Markdown 文件。
3. 编辑完成后，按 `C-x LEFT` 返回刚才的目录文档。
4. 如果想再次前进回来，可以按 `C-x RIGHT`。


## 列表编辑

### 无序列表

输入 '- ' 回车就是有序列表.

| 命令                        | 快捷键        | 操作                 |
|-----------------------------|---------------|----------------------|
| `markdown-insert-list-item` | `M-RET`       | 新建同级列表项       |
| `markdown-move-up`          | `C-c <up>`    | 上移当前标题或列表项 |
| `markdown-move-down`        | `C-c <down>`  | 下移当前标题或列表项 |
| `markdown-promote`          | `C-c <left>`  | 提升标题或列表层级   |
| `markdown-demote`           | `C-c <right>` | 降低标题或列表层级   |

### 有序列表

输入 '1. ' 回车就是有序列表.

| 命令                        | 快捷键  | 操作           |
|-----------------------------|---------|----------------|
| `markdown-insert-list-item` | `M-RET` | 新建同级列表项 |

### TODO列表

输入 '- [ ] ' 就是todo 列表.

| 命令                        | 快捷键  | 操作           |
|-----------------------------|---------|----------------|
| `markdown-insert-list-item` | `M-RET` | 新建同级列表项 |

## 表格

| 命令                            | 快捷键          | 操作             |
|---------------------------------|-----------------|------------------|
| `markdown-insert-table`         | `C-c C-s t`     | 插入表格         |
| `markdown-table-insert-column`  | `C-c S-<right>` | 插入列           |
| `markdown-table-delete-column`  | `C-c S-<left>`  | 删除列           |
| `markdown-table-insert-row`     | `C-c S-<down>`  | 插入行           |
| `markdown-table-delete-row`     | `C-c S-<up>`    | 删除行           |
| `markdown-table-transpose`      | `C-c C-c t`     | 转置表格         |
| `markdown-table-sort-lines`     | `C-c C-c ^`     | 按列排序         |
| `markdown-table-convert-region` | `C-c C-c \|`    | 将区域转换成表格 |


## 代码块与预览

| 命令                             | 快捷键      | 操作              |
|----------------------------------|-------------|-------------------|
| `markdown-insert-gfm-code-block` | `C-c C-s C` | 插入 GFM 代码块   |
| `markdown-edit-code-block`       | `C-c '`     | 编辑当前代码块    |
| `markdown-preview`               | `C-c C-c p` | 预览 Markdown     |
| `markdown-export`                | `C-c C-c e` | 导出 Markdown     |
| `markdown-export-and-preview`    | `C-c C-c v` | 导出并预览        |
| `markdown-open`                  | `C-c C-c o` | 打开导出后的文件  |
| `markdown-live-preview-mode`     | `C-c C-c l` | 切换 live preview |


## 显示切换

| 命令                                           | 快捷键        | 操作                         |
|------------------------------------------------|---------------|------------------------------|
| `markdown-toggle-markup-hiding`                | `C-c C-x C-m` | 隐藏或显示 Markdown 标记符号 |
| `markdown-toggle-inline-images`                | `C-c C-x C-i` | 隐藏或显示行内图片           |
| `markdown-toggle-url-hiding`                   | `C-c C-x C-l` | 隐藏或显示链接 URL           |
| `markdown-toggle-fontify-code-blocks-natively` | `C-c C-x C-f` | 切换代码块原生高亮           |


## 当前环境附加快捷键

这些不是 `markdown-mode` 默认绑定，是当前 `init.el` 里的自定义：

| 命令 | 快捷键 | 操作                           |
|------|--------|--------------------------------|
|      | `F8`   | 打开并聚焦 `imenu-list` 侧边栏 |
|      | `F9`   | 在右侧打开当前目录的 `dired`   |


## 说明

- `C-c C-s` 是最常用的样式前缀键，标题、加粗、代码块、表格都从这里进入。
- `C-c C-c` 是命令前缀键，预览、导出、整理编号、表格处理都从这里进入。
- 如果忘了按键，可以用 `C-h k` 先按快捷键查询，或者 `M-x describe-mode` 查看当前模式帮助。
