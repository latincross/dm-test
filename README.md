# dm-test — DM v8.5.7 schema-tracker 补丁 + dm-worker 构建

## 问题

DM 增量同步到 **MySQL 8.0 下游**时，schema-tracker 初始化报错：

```
Error 1231 (42000): Variable 'sql_mode' can't be set to 'NO_AUTO_CREATE_USER'
code=44016 class=schema-tracker / code=38032
```

## 根因

`dm/pkg/schema/tracker.go` 中 `initDownStreamSQLModeAndParser()` 使用
`mysql.DefaultSQLMode` 拼接 `SET SESSION SQL_MODE = '...'` 发给下游。
该常量包含 `NO_AUTO_CREATE_USER`，此模式已在 MySQL 8.0 中被移除，下游 8.0 直接拒绝。

## 补丁

- 新增 `fixedSQLMode` 常量：`mysql.DefaultSQLMode` 去掉 `NO_AUTO_CREATE_USER`
- `initDownStreamSQLModeAndParser` 内 3 处 `mysql.DefaultSQLMode` 替换为 `fixedSQLMode`
- **不修改** tidb 主仓 `DefaultSQLMode` 常量

## 文件

| 文件 | 说明 |
|------|------|
| `patches/tracker.go.patch` | unified diff 补丁，可干净应用于 tiflow v8.5.7 |
| `patches/tracker.go` | 补丁后的完整文件（可离线直接替换） |

## 构建

通过 GitHub Actions 自动构建：

1. 克隆 tiflow v8.5.7
2. 应用 `patches/tracker.go.patch`
3. `make dm-worker` 编译
4. 上传产物（二进制 + 补丁包）

触发方式：push 到 main 分支，或在 Actions 页面手动 `workflow_dispatch`。

## 产物

构建成功后在 Actions 页面下载：
- `dm-worker-v8.5.7-patched` — dm-worker 二进制（linux/amd64）
- `dm-worker-v8.5.7-patched-full` — 含二进制、补丁、校验和的 tar.gz 包
