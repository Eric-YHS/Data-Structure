# GitHub 到语雀同步流程

## 本地仓库位置

```bash
/Users/eric/Desktop/考研/数据结构
```

## 日常流程

1. 在 ChatGPT Web 端或 GitHub Web 端修改仓库内容。
2. 本地执行拉取：

```bash
cd /Users/eric/Desktop/考研/数据结构
git pull --ff-only origin main
```

3. 使用 Yuque MCP 读取 Markdown 文件并更新语雀文档。

## 语雀同步准备

需要在 `~/.codex/mcp/yuque.env` 中配置：

```bash
YUQUE_PERSONAL_TOKEN='你的语雀 token'
```

配置完成后重启 Codex，让 `yuque` MCP server 生效。

## 建议映射

| GitHub 文件 | 语雀文档标题 |
| --- | --- |
| `README.md` | 数据结构考研笔记 |
| `notes/01-绪论.md` | 01 绪论 |
| `notes/02-线性表.md` | 02 线性表 |
| `notes/03-栈队列和数组.md` | 03 栈、队列和数组 |
| `notes/04-串.md` | 04 串 |
| `notes/05-树与二叉树.md` | 05 树与二叉树 |
| `notes/06-图.md` | 06 图 |
| `notes/07-查找.md` | 07 查找 |
| `notes/08-排序.md` | 08 排序 |
