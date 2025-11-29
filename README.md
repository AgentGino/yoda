# T-AI CLI

AI-powered command-line assistant that generates shell commands and code snippets using natural language.

## Quick Start

### Installation

```bash
pip install t-ai
```

### Setup

On first run, T-AI creates `~/.t-ai/config.json`. Add your API key:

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
t-ai <mode> <your question>
```

**Available modes:**
- `terminal` - Get shell commands
- `code` - Get code snippets

## Examples

```bash
# Shell commands
t-ai terminal list all files in current directory
t-ai terminal find files larger than 100MB
t-ai terminal compress this folder as zip

# Code snippets
t-ai code python function to sort a dictionary by value
t-ai code regex to validate email addresses
t-ai code fix this error: TypeError NoneType
```

## Configuration

Edit `~/.t-ai/config.json` to:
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

Then use: `t-ai sql create users table with email and password`

## Requirements

- Python 3.7+
- API key from OpenAI, OpenRouter, or compatible provider

## Development

```bash
git clone https://github.com/yourusername/t-ai.git
cd t-ai
pip install -e .
```

## License

MIT
