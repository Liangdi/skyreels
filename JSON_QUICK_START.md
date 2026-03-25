## 🎉 JSON 输出功能已成功添加！

我已经为 SkyReels SDK 添加了完整的 JSON 输出功能，现在你可以：

### ✅ 自动查看 API 响应 JSON

启用调试日志，自动输出所有 API 响应：

```bash
RUST_LOG=debug cargo run --example basic_usage
```

你会看到类似这样的输出：

```
[DEBUG] Raw API response (query): {"task_id":"api-text2video-default-...","status":"success",...}
```

### ✅ 手动格式化输出 JSON

使用新增的方法直接输出格式化的 JSON：

```rust
let response = client.text2video().get_task(task_id).await?;

// 输出美化的 JSON
println!("{}", response.pretty_print()?);

// 输出示例:
// {
//   "task_id": "api-text2video-default-20260325-xxx",
//   "msg": "success",
//   "code": 200,
//   "status": "success",
//   "data": {
//     "video_url": "https://...",
//     "duration": 5,
//     "resolution": "1920x1080"
//   }
// }
```

### ✅ 保存 JSON 到文件

```rust
let response = client.text2video().get_task(task_id).await?;

// 保存完整响应
let json = response.to_json()?;
tokio::fs::write("response.json", json).await?;
```

### 🔧 新增的方法

为所有响应类型添加了 JSON 输出方法：

- `TaskResponse::to_json()` - 转换为 JSON 字符串
- `TaskResponse::pretty_print()` - 格式化输出 JSON
- `SubmitResponse::to_json()` - 转换为 JSON 字符串
- `SubmitResponse::pretty_print()` - 格式化输出 JSON

### 📚 新增示例和文档

1. **[examples/json_output.rs](examples/json_output.rs)** - JSON 输出示例
   ```bash
   cargo run --example json_output
   ```

2. **[JSON_OUTPUT.md](JSON_OUTPUT.md)** - 详细使用文档
   - 功能说明
   - 使用场景
   - 调试技巧
   - 故障排除

3. **[JSON_FEATURES.md](JSON_FEATURES.md)** - 实现总结文档

### 🚀 快速开始

```bash
# 1. 运行专门的 JSON 输出示例
cargo run --example json_output

# 2. 或者启用调试日志查看所有 API 响应
RUST_LOG=debug cargo run --example basic_usage

# 3. 在代码中使用
let response = client.text2video().get_task(task_id).await?;
println!("{}", response.pretty_print()?);
```

### 🎯 主要特性

- ✅ **自动化** - DEBUG 级别自动输出原始 JSON
- ✅ **格式化** - 美化的 JSON 输出
- ✅ **保存** - 轻松保存 JSON 到文件
- ✅ **调试** - 完整的 API 响应日志
- ✅ **文档** - 详细的使用说明和示例

### 📝 更新的文件

- ✅ `src/text2video.rs` - 添加 JSON 功能
- ✅ `examples/basic_usage.rs` - 更新示例
- ✅ `examples/json_output.rs` - 新增示例
- ✅ `JSON_OUTPUT.md` - 使用文档
- ✅ `JSON_FEATURES.md` - 功能总结

现在你可以方便地查看、调试和保存 API 返回的 JSON 数据了！🎊
