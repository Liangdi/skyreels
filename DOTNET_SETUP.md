# 🎯 快速开始指南

## 第一次使用？跟着这个步骤来：

### 1️⃣ 创建环境变量文件

```bash
cp .env.example .env
```

### 2️⃣ 编辑 .env 文件，添加你的 API 密钥

```env
SKYREELS_API_KEY=your_actual_api_key_here
```

### 3️⃣ 测试环境配置

```bash
cargo run --example test_env
```

你应该看到类似这样的输出：

```
=== SkyReels SDK Environment Test ===

✅ Loaded .env file from: /path/to/.env

Checking environment variables...

✅ SKYREELS_API_KEY is set!
   Key prefix: your_act...****

=== Test Summary ===
If all checks passed ✅, you can run other examples:
  cargo run --example basic_usage
  cargo run --example complete_workflow
```

### 4️⃣ 运行你的第一个示例

```bash
cargo run --example basic_usage
```

## 📋 所有示例说明

| 示例 | 说明 | 命令 |
|------|------|------|
| 🔧 **test_env** | 测试环境配置是否正确 | `cargo run --example test_env` |
| 🚀 **basic_usage** | 基础使用示例 | `cargo run --example basic_usage` |
| 🎬 **complete_workflow** | 完整工作流程 | `cargo run --example complete_workflow` |
| ❌ **error_handling** | 错误处理示例 | `cargo run --example error_handling` |
| ⚙️ **custom_client** | 自定义客户端配置 | `cargo run --example custom_client` |

## 🔑 获取 API 密钥

1. 访问 [SkyReels 官网](https://skyreels.ai)
2. 注册或登录账户
3. 在控制台获取 API 密钥
4. 将密钥添加到 `.env` 文件

## ⚠️ 安全提示

- ❌ **不要**提交 `.env` 文件到 git
- ✅ **可以**提交 `.env.example` 文件
- 🔒 保护好你的 API 密钥
- 🔄 定期更换 API 密钥

## 🆘 常见问题

### Q: 提示 "SKYREELS_API_KEY environment variable not set"

**A**: 检查以下几点：
1. 是否创建了 `.env` 文件？
2. API 密钥是否正确填写？
3. 文件是否在项目根目录？

### Q: dotenv 不工作

**A**: 确保：
1. 从项目根目录运行示例
2. `.env` 文件命名正确（不是 `.env.txt`）
3. 变量名拼写正确（`SKYREELS_API_KEY`）

### Q: 想不用 .env 文件

**A**: 可以直接设置环境变量：

```bash
export SKYREELS_API_KEY="your_api_key"
cargo run --example basic_usage
```

## 📚 更多文档

- [完整 README](README.md) - 详细的 API 文档
- [环境配置指南](ENV_SETUP.md) - 深入的环境变量设置说明
- [实现文档](IMPLEMENTATION.md) - SDK 架构和设计说明

## 🎉 开始使用

环境配置完成后，你就可以开始使用 SkyReels SDK 了！

查看 [examples/](examples/) 目录了解更多使用示例。
