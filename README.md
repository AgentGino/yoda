# Yoda CLI

AI-powered command-line assistant that generates shell commands and code snippets using natural language.

## Quick Start

### Installation

```bash
pip install yoda-cli
```

### Setup

On first run, Yoda creates `~/.yoda/config.json`. Add your API key:

```json
{
  "ai": {
    "apikey": "your-api-key-here",
    "apiurl": "https://api.openai.com/v1/chat/completions",
    "defaultmodel": "gpt-4o"
  }
}
```

**Supported providers:** OpenAI, OpenRouter, or any OpenAI-compatible API

### Usage

```bash
yoda <mode> <your question>
```

**Available modes:**
- `terminal` - Get shell commands
- `code` - Get code snippets

## Examples

```bash
# Shell commands
yoda terminal list all files in current directory
yoda terminal find files larger than 100MB
yoda terminal compress this folder as zip

# Code snippets
yoda code python function to sort a dictionary by value
yoda code regex to validate email addresses
yoda code fix this error: TypeError NoneType
```

## Configuration

Edit `~/.yoda/config.json` to:
- Change API provider (OpenAI, OpenRouter, etc.)
- Switch models
- Add custom modes
- Customize prompts

**Example with OpenRouter:**
```json
{
  "ai": {
    "apikey": "sk-or-v1-...",
    "apiurl": "https://openrouter.ai/api/v1/chat/completions",
    "defaultmodel": "anthropic/claude-3.5-sonnet"
  }
}
```

**Add custom modes:**
```json
{
  "prompts": {
    "sql": {
      "prompt": "Provide only SQL queries without explanations.",
      "model": "gpt-4o"
    }
  }
}
```

Then use: `yoda sql create users table with email and password`

## Requirements

- Python 3.7+
- API key from OpenAI, OpenRouter, or compatible provider

## Development

```bash
git clone https://github.com/yourusername/yoda-cli.git
cd yoda-cli
pip install -e .
```

## License

MIT
