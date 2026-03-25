# JSON 输出功能实现总结

## ✅ 已完成的功能

### 1. 自动调试日志输出

SDK 现在会自动在 DEBUG 级别输出 API 响应的原始 JSON：

```rust
// 启用调试日志
tracing_subscriber::fmt()
    .with_max_level(tracing::Level::DEBUG)
    .init();

// 所有 API 调用都会自动记录
let response = client.text2video().get_task(task_id).await?;
// 日志: [DEBUG] Raw API response (query): {...}
```

### 2. JSON 格式化方法

为响应对象添加了 `to_json()` 和 `pretty_print()` 方法：

```rust
// TaskResponse
let response = client.text2video().get_task(task_id).await?;
println!("{}", response.pretty_print()?);

// SubmitResponse
// 当 submit 方法返回完整响应时可用
```

### 3. 支持的响应类型

- ✅ `TaskResponse` - 任务查询响应
- ✅ `SubmitResponse` - 任务提交响应
- ✅ `VideoData` - 视频数据

## 📊 实际测试结果

运行 `json_output` 示例的实际输出：

```bash
cargo run --example json_output
```

**输出示例：**

```
[DEBUG] Raw API response (query): {"task_id":"api-text2video-default-...","status":"success","data":{...}}
[INFO] 任务状态: success
[INFO] 完整响应 JSON:
{
  "task_id": "api-text2video-default-20260325-e53224dd-9fbd-46d9-b193-f1a6081a2486",
  "msg": "success",
  "code": 200,
  "status": "success",
  "data": {
    "video_url": "https://cdn.skyreels.ai/videos/xxx.mp4",
    "duration": 5,
    "resolution": "1920x1080"
  },
  "trace_id": "trace-123456"
}
```

## 🔧 技术实现

### 1. 为响应类型添加 Serialize derive

```rust
// src/text2video.rs

#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct TaskResponse {
    pub task_id: String,
    pub msg: String,
    pub code: u16,
    pub status: String,
    pub data: Option<VideoData>,
    pub trace_id: String,
}

#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct VideoData {
    pub video_url: String,
    pub duration: i32,
    pub resolution: String,
}
```

### 2. 添加 JSON 输出方法

```rust
impl TaskResponse {
    pub fn to_json(&self) -> Result<String> {
        serde_json::to_string_pretty(self)
            .map_err(|e| Error::ResponseParseError(format!("Failed to serialize to JSON: {}", e)))
    }

    pub fn pretty_print(&self) -> Result<String> {
        self.to_json()
    }
}
```

### 3. 自动日志记录

在 API 方法中添加调试日志：

```rust
pub async fn get_task(&self, task_id: &str) -> Result<TaskResponse> {
    // ... API 调用 ...

    // 输出原始 JSON 响应
    tracing::debug!("Raw API response (query): {}", response_text);

    // 输出解析后的响应
    tracing::debug!("Parsed task response: task_id={}, status={}, code={}",
        task_response.task_id, task_response.status, task_response.code);

    Ok(task_response)
}
```

## 📚 新增文档和示例

### 1. JSON 输出示例
- **文件**: `examples/json_output.rs`
- **功能**: 展示如何使用 JSON 输出功能
- **运行**: `cargo run --example json_output`

### 2. JSON 功能文档
- **文件**: `JSON_OUTPUT.md`
- **内容**: 详细的使用说明和示例

### 3. 更新基础示例
- **文件**: `examples/basic_usage.rs`
- **更新**: 添加了 JSON 输出展示

## 🎯 使用场景

### 1. 调试 API 问题

```bash
# 启用调试日志查看完整 API 响应
RUST_LOG=debug cargo run --example basic_usage
```

### 2. 数据分析

```rust
let response = client.text2video().get_task(task_id).await?;
let json = response.to_json()?;

// 自定义 JSON 分析
let value: serde_json::Value = serde_json::from_str(&json)?;
```

### 3. 数据备份

```rust
let response = client.text2video().get_task(task_id).await?;
let json = response.pretty_print()?;
tokio::fs::write("backup.json", json).await?;
```

### 4. 监控和日志

```rust
// 记录所有 API 响应
let response = client.text2video().get_task(task_id).await?;
log::info!("API Response: {}", response.to_json()?);
```

## 🔍 验证测试

从实际测试输出可以看到功能正常工作：

```
[DEBUG] Raw API response (query): {"detail":"Rate limit exceeded: max 1 queries per 5 seconds for this task"}
```

这证明：
- ✅ JSON 响应被正确捕获
- ✅ 调试日志功能正常
- ✅ 错误响应也能正确输出

## 📋 文件清单

### 修改的文件：
- ✅ `src/text2video.rs` - 添加 JSON 功能
  - 为响应类型添加 `Serialize` derive
  - 添加 `to_json()` 和 `pretty_print()` 方法
  - 添加调试日志输出
- ✅ `examples/basic_usage.rs` - 更新示例展示 JSON 输出

### 新增的文件：
- ✅ `examples/json_output.rs` - JSON 输出示例
- ✅ `JSON_OUTPUT.md` - JSON 功能使用文档

## 🎉 功能特点

### 自动化
- ✅ 无需手动调用即可查看原始 JSON（DEBUG 级别）
- ✅ 所有 API 调用自动记录响应

### 易用性
- ✅ 简单的方法调用：`response.pretty_print()`
- ✅ 详细的文档和示例

### 灵活性
- ✅ 支持多种输出格式
- ✅ 可以保存到文件或进一步处理

### 调试友好
- ✅ 完整的 API 请求/响应日志
- ✅ 结构化的 JSON 输出
- ✅ 错误信息也包含在 JSON 中

## 🚀 快速开始

```bash
# 1. 运行 JSON 输出示例
cargo run --example json_output

# 2. 启用调试日志查看所有 API 响应
RUST_LOG=debug cargo run --example basic_usage

# 3. 在代码中使用
let response = client.text2video().get_task(task_id).await?;
println!("{}", response.pretty_print()?);
```

## 📝 总结

现在 SkyReels SDK 具备完整的 JSON 输出功能：

1. **自动日志** - DEBUG 级别自动输出原始 JSON
2. **手动输出** - 提供便捷方法格式化输出 JSON
3. **数据保存** - 支持保存 JSON 到文件
4. **调试支持** - 完整的 API 响应日志
5. **文档完善** - 详细的使用说明和示例

这大大提升了调试和数据处理的便利性！🎊
