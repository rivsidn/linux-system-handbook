
## 表格

### 构建表格

1. 输入Header

   ```org
   | name | phone | Age |
   ```

2. 执行`C-c RET`

  ```org
  | Name | Phone | Age |
  |------+-------+-----|
  |      |       |     |
  ```

### 快捷键

| 命令                                      | 快捷键    | 操作                       |
|-------------------------------------------|-----------|----------------------------|
| `org-table-create-or-convert-from-region` | `C-c  \|` | 创建表格                   |
| `org-ctrl-c-ctrl-c`                       | `C-c C-c` | 对齐表格                   |
| `org-cycle`                               | `Tab`     | 对齐表格，移动到下一个区域 |
| `org-shifttab`                            | `S-Tab`   | 对齐表格，移动到上一个区域 |
| `org-return`                              | `RET`     | 对齐表格，移动到下一行     |

