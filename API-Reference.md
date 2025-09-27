<html><head></head><body><h1>API Reference</h1>
<p>This document provides technical details about Xang's internal structure and integration points.</p>
<h2>Command Line Interface</h2>
<h3>Basic Syntax</h3>
<pre><code class="language-bash">xang [options] [command]
</code></pre>
<h3>Options</h3>

Option | Description | Example
-- | -- | --
--help, -h | Show help message | xang --help
--version, -v | Show version information | xang --version
--config | Specify config file path | xang --config /path/to/config.json
--mode | Set initial mode | xang --mode chat


<h2>Internal Architecture</h2>
<h3>Core Components</h3>
<p><strong>Engine (<code>ai/engine.go</code>)</strong></p>
<ul>
<li>Handles Gemini API communication</li>
<li>Manages conversation context</li>
<li>Processes streaming responses</li>
</ul>
<p><strong>UI (<code>ui/ui.go</code>)</strong></p>
<ul>
<li>Terminal interface management</li>
<li>Event handling</li>
<li>Character animation system</li>
</ul>
<p><strong>Configuration (<code>config/config.go</code>)</strong></p>
<ul>
<li>Configuration file management</li>
<li>System environment detection</li>
<li>Settings validation</li>
</ul>
<p><strong>Runner (<code>run/runner.go</code>)</strong></p>
<ul>
<li>Command execution</li>
<li>Interactive process management</li>
<li>Safety checks</li>
</ul>
<h3>Data Structures</h3>
<p><strong>EngineExecOutput</strong></p>
<pre><code class="language-go">type EngineExecOutput struct {
    Command     string `json:"cmd"`
    Explanation string `json:"exp"`
    Executable  bool   `json:"exec"`
}
</code></pre>
<p><strong>EngineChatStreamOutput</strong></p>
<pre><code class="language-go">type EngineChatStreamOutput struct {
    content    string
    last       bool
    interrupt  bool
    executable bool
}
</code></pre>
<p><strong>Config</strong></p>
<pre><code class="language-go">type Config struct {
    ai     AiConfig
    user   UserConfig  
    system *system.Analysis
}
</code></pre>
<h2>Integration Points</h2>
<h3>Shell Integration</h3>
<p><strong>Bash/Zsh Integration:</strong></p>
<pre><code class="language-bash"># Add to ~/.bashrc or ~/.zshrc
alias x="xang"
alias ask="xang"

# Function for complex integration
xang_help() {
    local cmd="$1"
    echo "Explaining command: $cmd" | xang
}
</code></pre>
<p><strong>Command Completion:</strong></p>
<pre><code class="language-bash"># Basic completion (add to shell profile)
_xang_completion() {
    local cur prev opts
    cur="${COMP_WORDS[COMP_CWORD]}"
    prev="${COMP_WORDS[COMP_CWORD-1]}"
    opts="--help --version --config --mode"
    
    COMPREPLY=( $(compgen -W "${opts}" -- ${cur}) )
}
complete -F _xang_completion xang
</code></pre>
<h3>Process Integration</h3>
<p><strong>Exit Codes:</strong></p>
<ul>
<li><code>0</code>: Success</li>
<li><code>1</code>: General error</li>
<li><code>2</code>: Configuration error</li>
<li><code>3</code>: API error</li>
<li><code>4</code>: Command execution error</li>
</ul>
<p><strong>Signal Handling:</strong></p>
<ul>
<li><code>SIGINT</code> (Ctrl+C): Graceful interruption</li>
<li><code>SIGTERM</code>: Clean shutdown</li>
<li><code>SIGUSR1</code>: Reload configuration (if implemented)</li>
</ul>
<h2>API Communication</h2>
<h3>Gemini API Integration</h3>
<p><strong>Endpoints Used:</strong></p>
<ul>
<li><code>https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent</code></li>
<li><code>https://generativelanguage.googleapis.com/v1beta/models/{model}:streamGenerateContent</code></li>
</ul>
<p><strong>Request Format:</strong></p>
<pre><code class="language-json">{
  "contents": [
    {
      "parts": [{"text": "user prompt"}],
      "role": "user"
    }
  ],
  "systemInstruction": {
    "parts": [{"text": "system prompt"}]
  }
}
</code></pre>
<p><strong>Response Format:</strong></p>
<pre><code class="language-json">{
  "candidates": [
    {
      "content": {
        "parts": [{"text": "AI response"}],
        "role": "model"
      }
    }
  ]
}
</code></pre>
<h3>Error Handling</h3>
<p><strong>API Error Codes:</strong></p>
<ul>
<li><code>400</code>: Bad Request - Invalid input</li>
<li><code>401</code>: Unauthorized - Invalid API key</li>
<li><code>403</code>: Forbidden - Quota exceeded</li>
<li><code>404</code>: Not Found - Invalid model</li>
<li><code>429</code>: Too Many Requests - Rate limited</li>
<li><code>500</code>: Internal Server Error - Service issue</li>
</ul>
<p><strong>Error Response Format:</strong></p>
<pre><code class="language-json">{
  "error": {
    "code": 400,
    "message": "Error description",
    "status": "INVALID_ARGUMENT"
  }
}
</code></pre>
<h2>Security Considerations</h2>
<h3>API Key Management</h3>
<p><strong>Storage Security:</strong></p>
<ul>
<li>Config file permissions: <code>600</code> (user read/write only)</li>
<li>Never log API keys</li>
<li>Support environment variable override</li>
</ul>
<p><strong>Validation:</strong></p>
<ul>
<li>Check key format before API calls</li>
<li>Handle authentication errors gracefully</li>
<li>Provide clear error messages</li>
</ul>
<h3>Command Execution Safety</h3>
<p><strong>Built-in Safety Checks:</strong></p>
<ul>
<li>Detect potentially destructive commands</li>
<li>Require confirmation for risky operations</li>
<li>Validate command syntax before execution</li>
</ul>
<p><strong>Dangerous Command Patterns:</strong></p>
<pre><code class="language-go">var dangerousPatterns = []string{
    "rm -rf",
    "sudo rm", 
    "mkfs",
    "dd if=",
    "&gt; /dev/",
    "chmod 777",
}
</code></pre>
<h2>Testing and Debugging</h2>
<h3>Debug Mode</h3>
<p>Enable debug logging:</p>
<pre><code class="language-bash">XANG_DEBUG=1 xang
</code></pre>
<p><strong>Debug Information Includes:</strong></p>
<ul>
<li>API request/response details</li>
<li>Configuration loading steps</li>
<li>Command execution details</li>
<li>Error stack traces</li>
</ul>
<h3>Testing API Connection</h3>
<p><strong>Manual API Test:</strong></p>
<pre><code class="language-bash">curl -H "Content-Type: application/json" \
     -H "Authorization: Bearer $GEMINI_API_KEY" \
     -d '{"contents":[{"parts":[{"text":"Hello"}]}]}' \
     https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent
</code></pre>
<h3>Logging</h3>
<p><strong>Log Levels:</strong></p>
<ul>
<li><code>ERROR</code>: Critical errors only</li>
<li><code>WARN</code>: Warnings and errors</li>
<li><code>INFO</code>: General information</li>
<li><code>DEBUG</code>: Detailed debugging</li>
</ul>
<p><strong>Log Format:</strong></p>
<pre><code>[TIMESTAMP] [LEVEL] [COMPONENT] Message
</code></pre>
<h2>Performance Optimization</h2>
<h3>Response Time Optimization</h3>
<p><strong>Model Selection:</strong></p>
<ul>
<li><code>gemini-1.5-flash</code>: Fastest responses</li>
<li><code>gemini-1.5-pro</code>: Balanced performance</li>
<li><code>gemini-pro</code>: Basic but reliable</li>
</ul>
<p><strong>Request Optimization:</strong></p>
<ul>
<li>Keep conversation history manageable</li>
<li>Use clear, specific prompts</li>
<li>Avoid unnecessary context</li>
</ul>
<h3>Memory Management</h3>
<p><strong>Memory Usage Patterns:</strong></p>
<ul>
<li>Configuration: ~1KB</li>
<li>Conversation history: Variable (managed automatically)</li>
<li>UI components: ~100KB</li>
<li>Total typical usage: &lt;10MB</li>
</ul>
<h2>Extension Points</h2>
<h3>Custom Renderers</h3>
<p>Future versions may support custom output renderers:</p>
<pre><code class="language-go">type Renderer interface {
    RenderContent(content string) string
    RenderError(error string) string
    RenderSuccess(message string) string
}
</code></pre>
<h3>Plugin System (Planned)</h3>
<p>Future plugin architecture:</p>
<pre><code class="language-go">type Plugin interface {
    Name() string
    Initialize(config Config) error
    ProcessCommand(input string) (*CommandResult, error)
}
</code></pre>
<p>This API reference provides the technical foundation for understanding and integrating with Xang. For implementation details, refer to the source code at https://github.com/Praatibh/xang.</p></body></html>