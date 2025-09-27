# Troubleshooting Guide

This guide helps you resolve common issues with Xang.

## Installation Issues

### curl: command not found

**Problem:** The install script fails with "curl: command not found"

**Solution:**
```bash
# On Ubuntu/Debian
sudo apt update && sudo apt install curl

# On CentOS/RHEL/Fedora
sudo yum install curl  # or dnf install curl

# Then retry installation
curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | bash
```

### Permission Denied During Installation

**Problem:** "Permission denied" when trying to install

**Solution:**
```bash
# Make sure you have sudo privileges
sudo whoami

# If the above fails, contact your system administrator
# Alternative: Install to user directory
mkdir -p ~/bin
curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | BINDIR="$HOME/bin" bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Binary Not Found After Installation

**Problem:** Command "xang" not found after installation

**Solution:**
```bash
# Check if binary exists
ls -la /usr/local/bin/xang

# If exists, check PATH
echo $PATH | grep -q "/usr/local/bin" && echo "PATH OK" || echo "PATH missing /usr/local/bin"

# Add to PATH if missing
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Test again
xang --version
```

## API and Configuration Issues

### Invalid API Key Error

**Problem:** "Error 401" or "Invalid API key"

**Solutions:**

1. **Check your API key:**
   ```bash
   cat ~/.config/xang.json
   ```
   Verify the key starts with "AI" and has the correct format.

2. **Get a new API key:**
   - Visit [[Google AI Studio](https://aistudio.google.com/app/apikey)](https://aistudio.google.com/app/apikey)
   - Generate a new API key
   - Update configuration

3. **Reconfigure Xang:**
   ```bash
   rm ~/.config/xang.json
   xang  # Will prompt for new API key
   ```

### Error 404: Model Not Found

**Problem:** "googleapi: Error 404" when making requests

**Solutions:**

1. **Update model in configuration:**
   ```json
   {
     "gemini_model": "gemini-pro"
   }
   ```

2. **Try alternative models:**
   - `gemini-pro`
   - `gemini-1.0-pro`
   - `models/gemini-pro`

3. **Check regional availability:**
   Some models may not be available in your region.

### Rate Limit Exceeded

**Problem:** "Error 429" or "Quota exceeded"

**Solutions:**

1. **Wait and retry** - Rate limits reset periodically
2. **Check your quota** at [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com)
3. **Reduce usage frequency**
4. **Upgrade your API plan** if needed

### Network Connection Issues

**Problem:** "Connection failed" or timeout errors

**Solutions:**

1. **Check internet connection:**
   ```bash
   ping google.com
   ```

2. **Check firewall/proxy:**
   ```bash
   curl -I https://generativelanguage.googleapis.com
   ```

3. **Bypass proxy if needed:**
   ```bash
   export NO_PROXY=generativelanguage.googleapis.com
   xang
   ```

## Display and Interface Issues

### Character Not Displaying Correctly

**Problem:** ASCII anime character shows squares, question marks, or other symbols

**Solutions:**

1. **Check terminal encoding:**
   ```bash
   echo $LANG
   # Should show UTF-8 encoding
   export LANG=en_US.UTF-8
   ```

2. **Update terminal:**
   - Use a modern terminal (iTerm2, Windows Terminal, GNOME Terminal)
   - Ensure Unicode support is enabled

3. **Font issues:**
   - Use a monospace font with Unicode support
   - Try fonts like "Fira Code", "JetBrains Mono", or system defaults

### Terminal Width Issues

**Problem:** Content wrapping incorrectly or display issues

**Solutions:**

1. **Check terminal size:**
   ```bash
   tput cols  # Should show width
   tput lines # Should show height
   ```

2. **Resize terminal window** to at least 80 characters wide

3. **Force terminal size:**
   ```bash
   export COLUMNS=80
   export LINES=24
   xang
   ```

### Colors Not Working

**Problem:** No colors or incorrect colors in output

**Solutions:**

1. **Check terminal color support:**
   ```bash
   tput colors  # Should show 256 or higher
   ```

2. **Enable color support:**
   ```bash
   export TERM=xterm-256color
   ```

3. **Terminal compatibility:**
   - Use terminals that support 256 colors
   - Avoid very old or basic terminals

## Command Execution Issues

### Commands Not Executing

**Problem:** Generated commands don't run or fail

**Solutions:**

1. **Check command syntax:**
   - Review the generated command carefully
   - Test it manually first

2. **Permission issues:**
   ```bash
   # If permission denied, try with sudo
   sudo [generated-command]
   ```

3. **Missing dependencies:**
   ```bash
   # Install required tools
   which docker || sudo apt install docker.io
   which git || sudo apt install git
   ```

### Sudo Password Prompts

**Problem:** Commands hang waiting for sudo password

**Solutions:**

1. **Run with proper sudo setup:**
   ```bash
   # Configure sudo timeout
   sudo visudo
   # Add: Defaults timestamp_timeout=30
   ```

2. **Use sudo -S for password from stdin:**
   The generated commands should handle this automatically.

3. **Passwordless sudo (advanced):**
   ```bash
   sudo visudo
   # Add: username ALL=(ALL) NOPASSWD: ALL
   ```

## Performance Issues

### Slow Response Times

**Problem:** Xang takes too long to respond

**Solutions:**

1. **Switch to faster model:**
   ```json
   {
     "gemini_model": "gemini-1.5-flash"
   }
   ```

2. **Check internet speed:**
   ```bash
   speedtest-cli
   ```

3. **Reduce request complexity:**
   - Use simpler, more direct prompts
   - Break complex requests into smaller parts

### Memory Usage

**Problem:** High memory usage or crashes

**Solutions:**

1. **Clear history:**
   ```bash
   # In Xang, press Ctrl+R to reset history
   ```

2. **Restart Xang periodically** for long sessions

3. **Check system resources:**
   ```bash
   free -h
   df -h
   ```

## File and Configuration Issues

### Configuration File Corrupted

**Problem:** Invalid JSON in configuration file

**Solutions:**

1. **Validate JSON:**
   ```bash
   cat ~/.config/xang.json | python -m json.tool
   ```

2. **Restore default configuration:**
   ```bash
   rm ~/.config/xang.json
   xang  # Will recreate with defaults
   ```

3. **Manual fix:**
   ```bash
   cp ~/.config/xang.json ~/.config/xang.json.backup
   nano ~/.config/xang.json
   ```

### Permission Issues

**Problem:** Cannot read or write configuration file

**Solutions:**

1. **Fix file permissions:**
   ```bash
   chmod 644 ~/.config/xang.json
   chown $USER:$USER ~/.config/xang.json
   ```

2. **Check directory permissions:**
   ```bash
   ls -ld ~/.config/
   chmod 755 ~/.config/
   ```

3. **Create missing directory:**
   ```bash
   mkdir -p ~/.config/
   ```

### Config Directory Missing

**Problem:** `~/.config` directory doesn't exist

**Solutions:**

1. **Create directory:**
   ```bash
   mkdir -p ~/.config
   chmod 755 ~/.config
   ```

2. **Set XDG config home:**
   ```bash
   export XDG_CONFIG_HOME="$HOME/.config"
   echo 'export XDG_CONFIG_HOME="$HOME/.config"' >> ~/.bashrc
   ```

## Build from Source Issues

### Go Not Installed

**Problem:** "go: command not found" when building from source

**Solutions:**

1. **Install Go:**
   ```bash
   # Ubuntu/Debian
   sudo apt update && sudo apt install golang-go
   
   # CentOS/RHEL/Fedora
   sudo yum install golang  # or dnf install golang
   
   # macOS with Homebrew
   brew install go
   ```

2. **Download from official site:**
   - Visit https://golang.org/dl/
   - Download and install for your OS

### Build Dependencies Missing

**Problem:** Build fails with missing dependencies

**Solutions:**

1. **Update Go modules:**
   ```bash
   cd xang-source-directory
   go mod tidy
   go mod download
   ```

2. **Clear module cache:**
   ```bash
   go clean -modcache
   go mod download
   ```

3. **Check Go version:**
   ```bash
   go version  # Should be 1.19 or later
   ```

## Runtime Errors

### Panic or Crash

**Problem:** Xang crashes with panic message

**Solutions:**

1. **Report the issue:**
   - Copy the full error message
   - Report at: https://github.com/Praatibh/xang/issues

2. **Restart with debug info:**
   ```bash
   XANG_DEBUG=1 xang
   ```

3. **Check system resources:**
   ```bash
   free -h
   df -h
   ```

### Hanging or Frozen

**Problem:** Xang stops responding

**Solutions:**

1. **Force quit:**
   - Press `Ctrl+C` to interrupt
   - If that fails, close terminal window

2. **Check for background processes:**
   ```bash
   ps aux | grep xang
   kill -9 [process-id]
   ```

3. **Clear any locks:**
   ```bash
   rm -f ~/.config/xang.lock  # If such file exists
   ```

## Getting Help

### Before Reporting Issues

1. **Update to latest version:**
   ```bash
   curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | bash
   ```

2. **Check existing issues:**
   Visit: https://github.com/Praatibh/xang/issues

3. **Gather system information:**
   ```bash
   uname -a
   xang --version
   echo $SHELL
   echo $TERM
   ```

### Reporting Bugs

Include this information in your bug report:

```
**System Information:**
- OS: [e.g., Ubuntu 22.04]
- Shell: [e.g., bash 5.1]
- Terminal: [e.g., GNOME Terminal]
- Xang version: [from xang --version]

**Problem Description:**
[Detailed description of the issue]

**Steps to Reproduce:**
1. [First step]
2. [Second step]
3. [And so on...]

**Expected Behavior:**
[What you expected to happen]

**Actual Behavior:**
[What actually happened]

**Error Messages:**
[Any error messages or logs]

**Configuration:**
[Relevant parts of ~/.config/xang.json]
```

### Community Support

- **GitHub Discussions:** https://github.com/Praatibh/xang/discussions
- **Issues:** https://github.com/Praatibh/xang/issues
- **Wiki:** https://github.com/Praatibh/xang/wiki

### Emergency Recovery

If Xang is completely broken:

1. **Complete uninstall and reinstall:**
   ```bash
   curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/uninstall.sh | bash
   curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | bash
   ```

2. **Reset all configuration:**
   ```bash
   rm -rf ~/.config/xang*
   rm -f ~/.xang*
   ```

3. **Use alternative installation:**
   ```bash
   # Install to user directory instead of system
   mkdir -p ~/bin
   BINDIR="$HOME/bin" curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | bash
   ```

## Frequently Asked Questions

### Why is Xang using so much network data?

Xang sends your prompts to Google's Gemini API, which requires internet. Each request uses minimal data (typically a few KB), but frequent use can add up.

### Can I use Xang offline?

No, Xang requires internet connection to communicate with the Gemini API. There's no offline mode currently.

### Is my data private?

Your prompts are sent to Google's Gemini API. Review Google's privacy policy for details. Your API key and configuration are stored locally.

### Can I use a different AI provider?

Currently, Xang only supports Google Gemini. Support for other providers may be added in future versions.

### Why do some commands ask for confirmation?

Xang asks for confirmation on potentially destructive operations (file deletions, system changes, etc.) for safety.

### Can I disable the anime character?

Currently, the character is integrated into the interface. Future versions may include a minimal mode option.

### How do I update Xang?

Run the installation script again:
```bash
curl -sS https://raw.githubusercontent.com/Praatibh/xang/main/install.sh | bash
```

This troubleshooting guide should resolve most common issues. If you encounter problems not covered here, please report them on GitHub.