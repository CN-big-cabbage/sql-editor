# SQL Editor

一款纯前端、零依赖的 SQL 编辑器，单个 HTML 文件即可运行，无需安装任何环境。

---

## 快速开始

### 方式一：直接打开（推荐用于纯编辑）

双击 `sql-editor.html`，在浏览器中打开即可使用。

> ⚠️ 此方式下，配置文件 `postgresql.cfg` 无法自动加载（浏览器安全限制），需手动点击工具栏的 **📁 加载** 按钮导入。

### 方式二：本地服务器（推荐用于完整功能）

将 `sql-editor.html` 和 `postgresql.cfg` 放在同一目录，启动本地服务器后访问：

```bash
# Python 3
python3 -m http.server 8080
# 访问 http://localhost:8080/sql-editor.html
```

本地服务器方式下，编辑器启动时会自动加载 `postgresql.cfg`，无需手动导入。

---

## 配置表结构

编辑器通过 `postgresql.cfg` 文件识别数据库表结构，从而提供自动补全功能。

### 文件格式

每行定义一张表，格式为：

```
表名:字段1:类型1,字段2:类型2,字段3:类型3
```

以 `#` 开头的行为注释，会被忽略。

### 示例

```
# 用户表
users:id:INTEGER,name:VARCHAR(100),email:VARCHAR(255),created_at:TIMESTAMP,status:VARCHAR(20)

# 订单表
orders:id:INTEGER,user_id:INTEGER,amount:DECIMAL(10,2),status:VARCHAR(20),created_at:TIMESTAMP

# 商品表
products:id:INTEGER,name:VARCHAR(200),price:DECIMAL(10,2),category:VARCHAR(50),stock:INTEGER
```

### 三种加载方式

| 方式 | 操作 |
|------|------|
| 自动加载 | 使用本地服务器时，启动后自动读取同目录的 `postgresql.cfg` |
| 手动导入 | 点击工具栏 **📁 加载** 按钮，选择本地 `.cfg` 文件 |
| 界面配置 | 点击工具栏 **⚙️ 配置** 按钮，直接在弹窗中编辑表结构，保存后自动下载 `postgresql.cfg` |

配置加载成功后，底部状态栏会显示已识别的表名列表。

---

## 自动补全

### 字段补全

在表名或别名后输入 `.`，自动弹出该表的字段列表。

```sql
SELECT users.▌        -- 触发 users 表的字段补全
SELECT u.▌            -- 触发别名 u 对应表的字段补全（需在 FROM 中定义别名）
```

### 表名补全

在以下 SQL 关键字后输入时，自动弹出匹配的表名列表：

| 关键字 | 示例 |
|--------|------|
| `FROM` | `SELECT * FROM u▌` |
| `JOIN` / `LEFT JOIN` / `RIGHT JOIN` / `INNER JOIN` | `FROM users JOIN o▌` |
| `INSERT INTO` | `INSERT INTO ord▌` |
| `UPDATE` | `UPDATE pro▌` |
| `DELETE FROM` | `DELETE FROM u▌` |
| `CREATE TABLE` | `CREATE TABLE new▌` |
| `ALTER TABLE` | `ALTER TABLE u▌` |
| `DROP TABLE` | `DROP TABLE o▌` |

输入前缀可实时过滤，不区分大小写。

### 补全操作

| 按键 | 操作 |
|------|------|
| `↓` / `↑` | 在候选项中上下移动 |
| `Enter` 或 `Tab` | 插入选中的候选项 |
| `Esc` | 关闭补全列表 |
| 鼠标点击 | 直接插入该项 |

---

## 多标签页

- 点击工具栏右侧的 **+** 新建标签页
- 点击标签页上的 **×** 关闭标签页（至少保留一个）
- **双击**标签页名称可重命名
- 所有标签页内容自动保存到浏览器本地存储，刷新页面不丢失

---

## 主题切换

点击工具栏的 **🎨 主题** 按钮，可在 7 种主题之间切换：

| 主题 | 风格 |
|------|------|
| 默认 | 深色（VS Code 风格） |
| 纯白 | 亮色 |
| 护眼绿 | 绿色护眼 |
| 护眼黄 | 黄色护眼 |
| 暗蓝 | GitHub 深色风格 |
| 暗紫 | 紫色深色 |
| 高对比 | 高对比度无障碍 |

主题选择会自动保存，下次打开仍生效。

---

## 键盘快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + E` / `⌘ + E` | 复制上一行到当前行 |
| `Ctrl + D` / `⌘ + D` | 删除当前行 |
| `Tab`（无补全时） | 插入两个空格缩进 |

---

## 编辑器大小调整

拖动编辑区底部的 **拖拽条**，可上下调整编辑区高度。调整后的高度自动保存，刷新页面仍保持。

---

## 状态栏

编辑器底部状态栏实时显示：

- **光标位置**：当前所在行号和列号（如 `Line 5, Col 12`）
- **已加载表**：当前识别到的所有表名
- **快捷键提示**：Ctrl+E 和 Ctrl+D 的功能说明

---

## 文件说明

```
sql-editor.html    # 编辑器主体，所有功能均在此文件中
postgresql.cfg     # 表结构配置文件，与 HTML 同目录放置
```
