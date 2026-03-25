# JSON 输出功能说明

## 📋 概述

SkyReels SDK 现在支持输出 API 返回的 JSON 数据，方便调试和数据保存。

## 🔧 功能特性

### 1. 自动调试日志

SDK 会自动记录 API 响应的原始 JSON 数据：

```rust
// 启用调试日志
tracing_subscriber::fmt()
    .with_max_level(tracing::Level::DEBUG)
    .init();

// 所有 API 调用都会自动记录原始 JSON 响应
let response = client.text2video().get_task(task_id).await?;
// 日志输出: Raw API response (query): {...}
```

### 2. 手动 JSON 输出

响应对象提供了 `to_json()` 和 `pretty_print()` 方法：

```rust
use skyreels_sdk::SkyReelsClient;

let client = SkyReelsClient::new("your_api_key");
let response = client.text2video().get_task(task_id).await?;

// 输出格式化的 JSON
println!("{}", response.pretty_print()?);

// 或者获取 JSON 字符串
let json_string = response.to_json()?;
```

### 3. 保存 JSON 到文件

```rust
let response = client.text2video().get_task(task_id).await?;

// 保存完整的响应
let json = response.to_json()?;
tokio::fs::write("response.json", json).await?;

// 或者使用 pretty_print()
let pretty_json = response.pretty_print()?;
tokio::fs::write("response_pretty.json", pretty_json).await?;
```

## 📊 支持的响应类型

### TaskResponse (任务查询响应)

```rust
use skyreels_sdk::SkyReelsClient;

let client = SkyReelsClient::new("your_api_key");
let response = client.text2video().get_task(task_id).await?;

// 查看完整响应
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
//   },
//   "trace_id": "trace-123"
// }
```

### SubmitResponse (任务提交响应)

```rust
let request = client.text2video()
    .submit_request("prompt")
    .build();

let task_id = client.text2video().submit(request).await?;

// 注意: submit() 方法目前只返回 task_id
// 如果需要完整的 SubmitResponse，需要修改方法签名
```

## 🎯 使用场景

### 1. 调试 API 问题

```rust
// 启用调试日志
RUST_LOG=debug cargo run --example json_output

// 查看完整的 API 请求和响应
// [DEBUG] Raw API response (query): {"task_id":"...","status":"success",...}
```

### 2. 数据分析

```rust
let response = client.text2video().get_task(task_id).await?;
let json = response.to_json()?;

// 解析 JSON 进行自定义分析
let value: serde_json::Value = serde_json::from_str(&json)?;
// 进行自定义处理...
```

### 3. 数据备份

```rust
// 批量保存任务数据
let task_ids = vec!["task1", "task2", "task3"];

for task_id in task_ids {
    let response = client.text2video().get_task(task_id).await?;
    let json = response.to_json()?;

    let filename = format!("backup_{}.json", task_id);
    tokio::fs::write(&filename, json).await?;
}
```

### 4. 监控和日志

```rust
// 记录所有 API 响应到日志文件
let response = client.text2video().get_task(task_id).await?;

if let Ok(json) = response.to_json() {
    log::info!("API Response: {}", json);
}
```

## 🚀 示例代码

### 基础 JSON 输出

```bash
cargo run --example json_output
```

### 启用调试日志

```bash
# 方式 1: 环境变量
RUST_LOG=debug cargo run --example basic_usage

# 方式 2: 代码中设置
tracing_subscriber::fmt()
    .with_max_level(tracing::Level::DEBUG)
    .init();
```

### 保存 JSON 到文件

```rust
use skyreels_sdk::SkyReelsClient;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    dotenv::dotenv().ok();
    tracing_subscriber::fmt().init();

    let client = SkyReelsClient::new("your_api_key");
    let response = client.text2video().get_task("task_id").await?;

    // 保存完整响应
    let json = response.pretty_print()?;
    tokio::fs::write("task_response.json", json).await?;

    println!("JSON saved to task_response.json");
    Ok(())
}
```

## 📝 JSON 响应格式

### 成功的任务查询响应

```json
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

### 进行中的任务响应

```json
{
  "task_id": "api-text2video-default-20260325-xxx",
  "msg": "Task is being processed",
  "code": 200,
  "status": "running",
  "data": null,
  "trace_id": "trace-789"
}
```

### 失败的任务响应

```json
{
  "task_id": "api-text2video-default-20260325-xxx",
  "msg": "Generation failed: invalid prompt",
  "code": 200,
  "status": "failed",
  "data": null,
  "trace_id": "trace-error"
}
```

## 🔍 调试技巧

### 1. 查看原始 API 响应

设置日志级别为 DEBUG：

```bash
RUST_LOG=skyreels_sdk=debug cargo run --example basic_usage
```

### 2. 保存所有响应用于分析

```rust
let response = client.text2video().get_task(task_id).await?;

// 保存到带时间戳的文件
let timestamp = chrono::Utc::now().format("%Y%m%d_%H%M%S");
let filename = format!("response_{}.json", timestamp);
tokio::fs::write(&filename, response.pretty_print()?).await?;
```

### 3. 比较不同响应

```rust
// 获取多个任务的响应
let responses = vec![
    client.text2video().get_task("task1").await?,
    client.text2video().get_task("task2").await?,
];

// 比较响应内容
for (i, response) in responses.iter().enumerate() {
    println!("Task {} status: {}", i + 1, response.get_status());
    println!("JSON:\n{}\n", response.pretty_print()?);
}
```

## 🛠️ 故障排除

### JSON 输出为空

检查响应是否成功：
```rust
let response = client.text2video().get_task(task_id).await?;

if response.is_success() {
    println!("{}", response.pretty_print()?);
} else {
    println!("Task not successful: {}", response.get_status());
}
```

### to_json() 方法失败

确保响应对象实现了 `Serialize` trait：
```rust
// 所有响应类型都已实现 Serialize
// TaskResponse, SubmitResponse, VideoData 等
```

### 调试日志不显示

确保设置了正确的日志级别：
```rust
tracing_subscriber::fmt()
    .with_max_level(tracing::Level::DEBUG)  // 重要!
    .init();
```

## 📚 相关文档

- [基础使用示例](examples/basic_usage.rs)
- [JSON 输出示例](examples/json_output.rs)
- [完整 API 文档](src/text2video.rs)

## 🎉 总结

现在你可以：
- ✅ 自动查看原始 API 响应（启用 DEBUG 日志）
- ✅ 手动格式化输出 JSON 数据
- ✅ 保存响应到文件用于分析
- ✅ 调试 API 集成问题
- ✅ 备份任务数据

这大大提升了调试和数据处理的便利性！
