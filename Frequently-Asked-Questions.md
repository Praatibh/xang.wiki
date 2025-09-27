## General Questions

### What is Xang?

Xang is an AI-powered terminal assistant that uses Google Gemini to convert natural language into executable terminal commands and provide AI assistance directly in your command line interface.

### How is Xang different from other AI assistants?

Xang is specifically designed for terminal use with features like:
- Direct command execution in your shell
- ASCII anime character with reactive expressions
- Context awareness of your system environment
- Specialized for command-line workflows

### Is Xang free to use?

Xang itself is open-source and free. However, it requires a Google Gemini API key, which has usage-based pricing. Google provides free tier access with generous limits for most users.

## Installation and Setup

### What operating systems are supported?

Xang supports:
- Linux (all major distributions)
- macOS
- Windows (via WSL - Windows Subsystem for Linux)

### Do I need programming knowledge to use Xang?

No programming knowledge is required. Xang is designed for users of all skill levels, from beginners learning command-line basics to advanced system administrators.

### How do I get a Gemini API key?

1. Visit [[Google AI Studio](https://aistudio.google.com/app/apikey)](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated key for use in Xang

### Can I use Xang without internet?

No, Xang requires internet connectivity to communicate with Google's Gemini API. All AI processing happens in the cloud.

## Usage Questions

### What's the difference between exec mode and chat mode?

- **Exec Mode (🚀)**: Generates executable terminal commands from natural language descriptions
- **Chat Mode (💬)**: Provides AI assistance, answers questions, and explanations without executing commands

### How do I switch between modes?

Press the `Tab` key to toggle between exec mode (🚀) and chat mode (💬).

### Why does Xang ask for confirmation before running commands?

Xang asks for confirmation on potentially destructive or system-changing operations to prevent accidental damage. This includes file deletions, system modifications, and commands that require elevated privileges.

### Can I customize what Xang considers "dangerous"?

Currently, the safety checks are built-in. Future versions may allow customization of safety levels through configuration.

### How do I view my command history?

Use the up (↑) and down (↓) arrow keys to navigate through your previous commands. History persists between sessions.

## Technical Questions

### Which Gemini model should I use?

- **gemini-1.5-flash** (Default): Fast, cost-effective, good for most use cases
- **gemini-1.5-pro**: More advanced reasoning, better for complex tasks
- **gemini-pro**: Basic model, good for simple commands

### How much does it cost to use Xang?

Costs depend on Google Gemini API usage:
- Free tier: Generous limits for personal use
- Paid tiers: Usage-based pricing, typically very affordable
- Check current pricing at [[Google AI pricing](https://ai.google.dev/pricing)](https://ai.google.dev/pricing)

### Can I use Xang in scripts or automation?

Xang is designed for interactive use. For automation, consider using the single-command mode:
```bash
xang "command description"
```

### Does Xang work with all shells?

Xang works with most common shells:
- bash
- zsh
- fish
- Others supported through system detection

### Can I integrate Xang with my IDE or editor?

Currently, Xang is a terminal-based tool. IDE integration is not available but may be considered for future versions.

## Privacy and Security

### What data does Xang send to Google?

Xang sends:
- Your natural language prompts
- Basic system information (OS, shell type) for context
- No personal files or sensitive data unless explicitly mentioned in prompts

### Is my API key secure?

Your API key is stored locally in `~/.config/xang.json`. Keep this file secure and don't share it. Set appropriate file permissions:
```bash
chmod 600 ~/.config/xang.json
```

### Can I review commands before execution?

Yes, in exec mode, Xang shows you the generated command and asks for confirmation before execution.

### What if I accidentally run a dangerous command?

Xang includes safety checks, but always:
1. Review generated commands carefully
2. Understand what they do before confirming
3. Keep backups of important data
4. Use version control for code projects

## Character and Interface

### Why is there an anime character?

The ASCII anime character provides visual feedback about Xang's current state (thinking, processing, happy, error) and adds personality to the terminal interface.

### Can I disable the character?

Currently, the character is integrated into the interface design. A minimal mode may be added in future versions.

### The character doesn't display correctly. What should I do?

This is usually a terminal encoding issue:
1. Ensure your terminal supports UTF-8
2. Try: `export LANG=en_US.UTF-8`
3. Use a modern terminal application
4. Check the [Troubleshooting Guide](Troubleshooting) for more solutions

### What do the different character expressions mean?

- **Normal face**: Idle/ready state
- **Thinking expression**: Processing your request
- **Happy/excited**: Successful operation
- **Error expression**: Something went wrong
- **Working expression**: Executing a command

## Customization

### How do I customize Xang's behavior?

Edit the `user_preferences` field in `~/.config/xang.json`. For example:
```json
{
  "user_preferences": "I prefer verbose output and detailed explanations for all commands"
}
```

### Can I change the default mode?

Yes, set `user_default_prompt_mode` in your configuration:
- `"exec"` for command mode
- `"chat"` for conversation mode

### How do I add custom aliases or shortcuts?

Add aliases to your shell profile (`.bashrc`, `.zshrc`):
```bash
alias x="xang"
alias ask="xang"
```

## Troubleshooting

### Xang is slow to respond

Try these solutions:
1. Switch to `gemini-1.5-flash` model for faster responses
2. Check your internet connection
3. Simplify your prompts
4. See the [Troubleshooting Guide](Troubleshooting) for more help

### I get "Error 401" or "Invalid API key"

1. Check your API key in `~/.config/xang.json`
2. Ensure it's correctly formatted and active
3. Generate a new key at [[Google AI Studio](https://aistudio.google.com/app/apikey)](https://aistudio.google.com/app/apikey)
4. Reconfigure: `rm ~/.config/xang.json && xang`

### Commands aren't working as expected

1. Review the generated command carefully
2. Check if required tools are installed
3. Verify file permissions
4. Try the command manually first
5. Use chat mode to ask for explanations

## Contributing and Development

### How can I contribute to Xang?

- Report bugs on [[GitHub Issues](https://github.com/Praatibh/xang/issues)](https://github.com/Praatibh/xang/issues)
- Submit feature requests
- Contribute code via pull requests
- Improve documentation
- Share usage examples

### Is the source code available?

Yes, Xang is open-source under the MIT license. View the source at: https://github.com/Praatibh/xang

### How do I build from source?

```bash
git clone https://github.com/Praatibh/xang.git
cd xang
go build -o xang .
```

### Can I request new features?

Absolutely! Open a feature request on [[GitHub Issues](https://github.com/Praatibh/xang/issues)](https://github.com/Praatibh/xang/issues) with:
- Clear description of the feature
- Use case examples
- Why it would be beneficial

## Advanced Usage

### Can I use Xang with pipes?

Yes, pipe output to Xang for analysis:
```bash
ls -la | xang "explain these file permissions"
ps aux | xang "find processes using most memory"
```

### How do I use Xang for complex workflows?

Break complex tasks into steps:
```
🚀 > create a new Python project with virtual environment and requirements file
🚀 > set up git repository with initial commit
🚀 > create basic project structure with src and tests directories
```

### Can I use Xang for learning?

Yes! Use chat mode to ask questions:
```
💬 > Explain the difference between chmod and chown
💬 > What are the best practices for bash scripting?
💬 > How do I debug network connectivity issues?
```

Still have questions? Check the [User Guide](User-Guide) or ask in [[GitHub Discussions](https://github.com/Praatibh/xang/discussions)](https://github.com/Praatibh/xang/discussions).