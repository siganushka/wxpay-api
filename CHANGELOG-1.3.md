# 更新日志

## 1.3.0 (2026-12-22)

### 变更

- 依赖 `siganushka/api-factory: ^1.3`，与同批发布的组件版本对齐
- 示例目录 `example/signature_uitls.php` 更正为 `signature_utils.php`

### 修复

- `NotifyHandler` 构造异步通知回复数据时，原先仅保留字符串值，导致非字符串值（如 `null`）被过滤；改为仅过滤 `null`

### 其它

- 补充 `OptionSet` 分支覆盖与 `InvalidSignatureException` 测试
- GitHub Actions 增加 PHP 8.6、8.7，并使用 `--testdox` 输出

> 本版本无破坏性变更（BC），可直接升级。
