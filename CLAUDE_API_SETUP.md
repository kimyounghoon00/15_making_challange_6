# Claude API Setup Guide for Positron IDE

## Overview
This guide will help you set up Claude API keys for use with Positron IDE.

## Prerequisites
- A Claude API account from Anthropic
- Positron IDE installed

## Step 1: Obtain Your API Key

1. Visit [Anthropic Console](https://console.anthropic.com/)
2. Sign up or log in to your account
3. Navigate to **API Keys** section
4. Click **Create Key**
5. Copy your API key (it will only be shown once!)

## Step 2: Configure Your Environment

### Option A: Using Environment Variables (Recommended)

1. Create a `.env` file in your project root:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your API key:
   ```bash
   ANTHROPIC_API_KEY=sk-ant-api03-...your-actual-key-here
   ```

3. Make sure `.env` is in your `.gitignore` (to avoid committing secrets):
   ```bash
   echo ".env" >> .gitignore
   ```

### Option B: System Environment Variables

**Linux/macOS:**
```bash
export ANTHROPIC_API_KEY="sk-ant-api03-...your-actual-key-here"
```

Add to `~/.bashrc` or `~/.zshrc` for persistence:
```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-api03-...your-actual-key-here"' >> ~/.bashrc
source ~/.bashrc
```

**Windows (PowerShell):**
```powershell
$env:ANTHROPIC_API_KEY="sk-ant-api03-...your-actual-key-here"
```

For persistence:
```powershell
[System.Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY', 'sk-ant-api03-...your-actual-key-here', 'User')
```

## Step 3: Configure Positron IDE

1. Open Positron IDE
2. Go to **Settings** or **Preferences**
3. Look for **AI Assistant** or **Claude** settings
4. Either:
   - Point to the environment variable `ANTHROPIC_API_KEY`, OR
   - Paste your API key directly (less secure)

## Step 4: Verify Setup

Test your configuration:

```python
import os
from anthropic import Anthropic

# Initialize the client
client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

# Test with a simple message
message = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello, Claude!"}
    ]
)

print(message.content)
```

## Available Models

- `claude-opus-4-5-20251101` - Most capable, best for complex tasks
- `claude-sonnet-4-5-20250929` - Balanced performance and speed (recommended)
- `claude-haiku-4-5-20250929` - Fastest, best for simple tasks

## Troubleshooting

### Issue: API key not recognized
- Verify the key starts with `sk-ant-api03-`
- Check for extra spaces or newlines
- Ensure environment variable is loaded: `echo $ANTHROPIC_API_KEY`

### Issue: Rate limit errors
- Check your API plan limits
- Implement exponential backoff
- Consider upgrading your plan

### Issue: Positron not detecting the key
- Restart Positron IDE after setting environment variables
- Check Positron's documentation for specific configuration paths
- Try setting the key directly in Positron settings

## Security Best Practices

1. **Never commit API keys** to version control
2. **Use `.env` files** and add them to `.gitignore`
3. **Rotate keys** periodically
4. **Use separate keys** for development and production
5. **Monitor usage** in the Anthropic Console

## Support

- Anthropic Documentation: https://docs.anthropic.com/
- Positron IDE Documentation: https://github.com/posit-dev/positron
- Anthropic Support: https://support.anthropic.com/

## Pricing

Check current pricing at: https://www.anthropic.com/pricing

Note: API usage is charged based on tokens processed.
