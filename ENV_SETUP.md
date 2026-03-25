# Environment Setup for SkyReels SDK Examples

## Quick Setup

### 1. Create `.env` File

Copy the example environment file:

```bash
cp .env.example .env
```

### 2. Add Your API Key

Edit the `.env` file and add your SkyReels API key:

```env
SKYREELS_API_KEY=your_actual_api_key_here
```

### 3. Run Examples

Now you can run any example, and it will automatically load your API key from the `.env` file:

```bash
cargo run --example basic_usage
cargo run --example complete_workflow
cargo run --example error_handling
cargo run --example custom_client
```

## Environment Variables

### Required

- `SKYREELS_API_KEY` - Your SkyReels API key (get it from https://skyreels.ai)

### Optional

- `SKYREELS_BASE_URL` - Custom API base URL (for testing or proxy)
  - Default: `https://api-gateway.skyreels.ai/api/v1`

## How It Works

The examples use the `dotenv` crate to automatically load environment variables from the `.env` file at runtime. This happens at the beginning of each example's `main` function:

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Load environment variables from .env file
    dotenv::dotenv().ok();

    // ... rest of the code
}
```

## Security Notes

⚠️ **Important**: The `.env` file contains sensitive information!

### Git Safety

The `.gitignore` file has been configured to ignore `.env` files, so your API keys won't be accidentally committed to git:

```
/target
.env
```

### Best Practices

1. **Never commit `.env` files** - They're in `.gitignore` for a reason
2. **Use `.env.example`** - This file is safe to commit and shows the required format
3. **Keep API keys secret** - Treat them like passwords
4. **Rotate keys regularly** - If a key is accidentally exposed, generate a new one
5. **Use different keys for dev/prod** - Don't use the same key everywhere

## Alternative: Manual Environment Variables

If you prefer not to use `.env` files, you can set environment variables directly:

### Linux/macOS

```bash
export SKYREELS_API_KEY="your_api_key_here"
cargo run --example basic_usage
```

To make it permanent, add to your `~/.bashrc` or `~/.zshrc`:

```bash
echo 'export SKYREELS_API_KEY="your_api_key_here"' >> ~/.bashrc
source ~/.bashrc
```

### Windows (PowerShell)

```powershell
$env:SKYREELS_API_KEY="your_api_key_here"
cargo run --example basic_usage
```

To make it permanent, use System Environment Variables or add to your PowerShell profile:

```powershell
[System.Environment]::SetEnvironmentVariable('SKYREELS_API_KEY', 'your_api_key_here', 'User')
```

### Windows (Command Prompt)

```cmd
set SKYREELS_API_KEY=your_api_key_here
cargo run --example basic_usage
```

## Troubleshooting

### "SKYREELS_API_KEY environment variable not set"

**Solution**: Make sure you've:
1. Created a `.env` file
2. Added your API key to the `.env` file
3. The `.env` file is in the project root directory

### Examples still can't find API key

**Solution**: Check that:
1. The `.env` file is in the correct location (project root)
2. The file is named exactly `.env` (not `.env.txt` or similar)
3. The variable name is exactly `SKYREELS_API_KEY` (case-sensitive)

### dotenv not working

**Solution**: Make sure you're running examples from the project root:

```bash
cd /path/to/skyreels-sdk
cargo run --example basic_usage
```

## Multiple Environments

You can create different `.env` files for different environments:

```bash
# Development
cp .env.example .env.development

# Production
cp .env.example .env.production

# Testing
cp .env.example .env.test
```

Then load the appropriate file:

```rust
// In your code
dotenv::from_filename(".env.development").ok();
```

Or via command line:

```bash
# Rename the appropriate env file temporarily
cp .env.development .env
cargo run --example basic_usage
```

## IDE Integration

### VS Code

If using VS Code with the Rust analyzer, you can add a `.env` file for the IDE to pick up environment variables:

1. Install the "DotENV" extension
2. Create a `.env` file in your project root
3. The extension will automatically load variables for IntelliSense

### JetBrains IDEs (CLion, IntelliJ IDEA, etc.)

1. Install the "EnvFile" plugin
2. Configure it to load your `.env` file when running examples
3. Settings → Build, Execution, Deployment → EnvFile

## Getting Your API Key

1. Visit [SkyReels](https://skyreels.ai)
2. Sign up or log in to your account
3. Navigate to API settings or dashboard
4. Generate or copy your API key
5. Add it to your `.env` file

## Support

If you encounter any issues with environment setup:

- Check the [main README](README.md) for general usage
- Review the [examples](examples/) for reference implementations
- Contact SkyReels support at support@skyreels.ai
