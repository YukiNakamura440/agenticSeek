# AgenticSeek: Private, Local Manus Alternative

<p align="center">
<img align="center" src="./media/agentic_seek_logo.png" width="300" height="300" alt="Agentic Seek Logo">
<p>

  [English](./README.md) | [Українська](./README_UK.md) | [Русский](./README_RU.md)


*A **100% local alternative to Manus AI**, this voice-enabled AI assistant autonomously browses the web, writes code, and plans tasks while keeping all data on your device. Tailored for local reasoning models, it runs entirely on your hardware, ensuring complete privacy and zero cloud dependency.*

## Features

* 🔒 **Fully Local & Private** - Everything runs on your machine — no cloud, no data sharing
* 🌐 **Smart Web Browsing** - Autonomous web search, reading, and form filling
* 💻 **Autonomous Coding** - Write, debug, and run code in Python, C, Go, Java
* 🧠 **Smart Agent Selection** - Automatically chooses the best AI agent for each task
* 📋 **Task Planning & Execution** - Breaks complex tasks into steps using multiple AI agents
* 🎙️ **Voice-Enabled** - Speech-to-text and text-to-speech capabilities (CLI mode)

## Quick Start

### Prerequisites
- Python 3.10+
- Docker & Docker Compose
- Chrome/Chromium browser

### Installation

1. **Clone and setup:**
```sh
git clone https://github.com/z3roai/agenticSeek.git
cd agenticSeek
mv .env.example .env
```

2. **Configure environment:**
```sh
# Edit .env file with your settings
WORK_DIR="/path/to/your/workspace"
```

3. **Setup local LLM (recommended):**
```sh
# Install Ollama and run a model
ollama pull deepseek-r1:14b
ollama serve
```

4. **Configure AgenticSeek:**
```ini
# config.ini
[MAIN]
is_local = True
provider_name = ollama
provider_model = deepseek-r1:14b
provider_server_address = http://127.0.0.1:11434
agent_name = Friday
```

5. **Start services:**
```sh
./start_services.sh full  # macOS/Linux
start ./start_services.cmd full  # Windows
```

6. **Access web interface:**
Visit `http://localhost:3000`

## Usage Examples

> *Make a snake game in python!*

> *Search for top cafes in Rennes, France and save three with addresses to rennes_cafes.txt*

> *Write a Go program to calculate factorial, save as factorial.go*

> *Search my summer_pictures folder for JPG files, rename with today's date*

## Hardware Requirements

| Model Size | GPU Memory | Performance |
|------------|------------|-------------|
| 7B | 8GB | ⚠️ Basic tasks only |
| 14B | 12GB | ✅ Good for most tasks |
| 32B | 24GB+ | 🚀 Excellent performance |
| 70B+ | 48GB+ | 💪 Best for complex tasks |

## Supported Providers

**Local (Recommended):**
- `ollama` - Easy local LLM serving
- `lm-studio` - Local model management
- `server` - Remote server setup

**API (Optional):**
- `openai` - ChatGPT API
- `google` - Gemini API
- `deepseek` - Deepseek API
- `togetherAI` - Various open models

## Troubleshooting

**ChromeDriver issues:** Download matching version from [Chrome for Testing](https://googlechromelabs.github.io/chrome-for-testing/)

**Connection issues:** Ensure `http://` prefix in `provider_server_address`

**Service startup:** Wait for backend to fully start (5+ minutes on first run)

## Contributing

I welcome contributions! See [Contributing Guide](./docs/CONTRIBUTING.md)

## Maintainer

- [z3roai](https://github.com/z3roai) | Kyiv Time

## License

GPL-3.0 License 