
Thank you for your interest in contributing to Xang! This guide will help you get started.

## Ways to Contribute

### 1. Report Issues
- Found a bug? [[Open an issue](https://github.com/Praatibh/xang/issues)](https://github.com/Praatibh/xang/issues)
- Have a feature request? [[Start a discussion](https://github.com/Praatibh/xang/discussions)](https://github.com/Praatibh/xang/discussions)
- Documentation unclear? Let us know!

### 2. Improve Documentation
- Fix typos or unclear explanations
- Add usage examples
- Create tutorials
- Expand the wiki

### 3. Submit Code Changes
- Bug fixes
- New features
- Performance improvements
- Code refactoring

### 4. Share Usage Examples
- Create example workflows
- Share interesting use cases
- Write blog posts or tutorials

## Development Setup

### Prerequisites

- Go 1.19 or later
- Git
- A Gemini API key for testing

### Getting Started

1. **Fork the repository**
   ```bash
   # Click "Fork" on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/xang.git
   cd xang
   ```

2. **Set up development environment**
   ```bash
   # Install dependencies
   go mod download
   
   # Build the project
   go build -o xang .
   
   # Test the build
   ./xang --version
   ```

3. **Create a development configuration**
   ```bash
   # Copy example config
   cp config/example.json ~/.config/xang.json
   # Edit with your API key
   nano ~/.config/xang.json
   ```

### Project Structure

```
xang/
├── ai/             # AI engine and API integration
├── config/         # Configuration management
├── history/        # Command history handling
├── run/            # Command execution
├── system/         # System detection
├── ui/             # User interface and character
├── main.go         # Entry point
├── go.mod          # Go dependencies
└── README.md       # Project documentation
```

### Key Components

**AI Engine (`ai/`):**
- `engine.go`: Main AI interaction logic
- `types.go`: Data structures for API responses

**UI System (`ui/`):**
- `ui.go`: Main interface controller
- `anime_character.go`: ASCII character animations
- `prompt.go`: Input handling
- `renderer.go`: Output formatting

**Configuration (`config/`):**
- `config.go`: Configuration file management
- `keys.go`: Configuration key constants

## Development Guidelines

### Code Style

**Follow Go conventions:**
- Use `gofmt` for formatting
- Follow effective Go practices
- Write clear, readable code
- Use meaningful variable names

**Example:**
```go
// Good
func (e *Engine) ExecCompletion(input string) (*EngineExecOutput, error) {
    ctx := context.Background()
    // ...
}

// Avoid
func (e *Engine) ec(i string) (*EEO, error) {
    // ...
}
```

### Testing

**Run existing tests:**
```bash
go test ./...
```

**Write tests for new features:**
```go
func TestNewFeature(t *testing.T) {
    // Arrange
    input := "test input"
    expected := "expected output"
    
    // Act
    result := NewFeature(input)
    
    // Assert
    if result != expected {
        t.Errorf("Expected %s, got %s", expected, result)
    }
}
```

### Documentation

**Comment your code:**
```go
// ProcessInput handles user input and returns formatted response
func ProcessInput(input string) string {
    // Clean and validate input
    cleaned := strings.TrimSpace(input)
    if cleaned == "" {
        return "Empty input"
    }
    
    // Process and return
    return fmt.Sprintf("Processed: %s", cleaned)
}
```

**Update documentation:**
- Update README if adding features
- Add wiki pages for major features
- Include usage examples

## Submitting Changes

### Before You Start

1. **Check existing issues** - avoid duplicating work
2. **Open an issue** for large features to discuss approach
3. **Start small** - fix bugs or add minor features first

### Making Changes

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Write clean, tested code
   - Follow existing patterns
   - Update documentation

3. **Test thoroughly**
   ```bash
   # Run tests
   go test ./...
   
   # Test manually
   go build -o xang .
   ./xang
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add feature: your feature description"
   ```

### Pull Request Process

1. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create pull request**
   - Go to GitHub and click "New pull request"
   - Fill out the template completely
   - Link any related issues

3. **Pull request template**
   ```markdown
   ## Description
   Brief description of changes
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Performance improvement
   
   ## Testing
   - [ ] Tests pass
   - [ ] Manual testing completed
   - [ ] New tests added (if applicable)
   
   ## Screenshots
   (If applicable)
   ```

### Code Review Process

**What to expect:**
- Maintainers will review within 1-2 weeks
- You may need to make changes based on feedback
- Be responsive to review comments

**Review criteria:**
- Code quality and style
- Test coverage
- Documentation completeness
- Performance impact
- Security considerations

## Feature Development

### Planning New Features

**Before implementing:**
1. Open an issue to discuss the feature
2. Get feedback from maintainers
3. Plan the implementation approach
4. Consider backward compatibility

**Design considerations:**
- User experience impact
- Performance implications
- Configuration options needed
- Testing requirements

### Example: Adding a New Character Expression

1. **Plan the feature**
   - What triggers the new expression?
   - How should it look?
   - When should it appear?

2. **Implement the code**
   ```go
   // In ui/anime_character.go
   var expressions = map[string][]string{
       // ... existing expressions
       "confused": {
           "  ╭─────────╮  ",
           "  │  ◔   ◕  │  ",
           "  │     ?    │  ",
           "  │confused..│  ",
           "  ╰─────────╯  ",
       },
   }
   ```

3. **Update the UI logic**
   ```go
   // In ui/ui.go
   case ai.UnknownCommandOutput:
       u.components.character.SetExpression("confused")
   ```

4. **Test the feature**
   ```bash
   go build -o xang .
   ./xang
   # Test triggering the confused state
   ```

5. **Document the change**
   - Update user guide
   - Add to changelog
   - Include in pull request

## Bug Fixes

### Finding Bugs

**Look for:**
- Issues labeled "bug"
- User reports in discussions
- Edge cases in existing functionality
- Performance bottlenecks

**Reproduce bugs:**
1. Follow the reported steps
2. Document your environment
3. Create minimal test case
4. Verify the issue exists

### Fixing Bugs

1. **Understand the root cause**
   ```bash
   # Use debug mode for investigation
   XANG_DEBUG=1 ./xang
   ```

2. **Write a test that reproduces the bug**
   ```go
   func TestBugFix(t *testing.T) {
       // Test should fail before fix, pass after
       input := "problematic input"
       result := ProcessInput(input)
       expected := "expected result"
       assert.Equal(t, expected, result)
   }
   ```

3. **Implement the fix**
   - Keep changes minimal and focused
   - Don't introduce new features while fixing bugs
   - Maintain backward compatibility

4. **Verify the fix**
   - Run existing tests
   - Test the specific bug scenario
   - Check for regressions

## Documentation Contributions

### Wiki Documentation

**Wiki structure:**
- **User-focused**: Getting Started, User Guide, FAQ
- **Technical**: API Reference, Architecture
- **Community**: Contributing, Changelog

**Writing guidelines:**
- Use clear, concise language
- Include practical examples
- Structure with headers and lists
- Add screenshots where helpful

### Code Documentation

**Function documentation:**
```go
// ProcessUserInput validates and processes user input for command generation.
// It returns a structured response containing the command and explanation.
//
// Parameters:
//   input: The raw user input string
//   mode: The current operating mode (exec or chat)
//
// Returns:
//   *ProcessResult: Contains processed command and metadata
//   error: Returns error if input is invalid or processing fails
func ProcessUserInput(input string, mode Mode) (*ProcessResult, error) {
    // Implementation
}
```

**Package documentation:**
```go
// Package ai provides the core AI engine functionality for Xang.
// It handles communication with the Gemini API and manages conversation context.
//
// The main entry point is the Engine struct which provides methods for
// both streaming and non-streaming completions.
package ai
```

## Release Process

### Version Numbering

Xang follows semantic versioning (SemVer):
- `MAJOR.MINOR.PATCH`
- `MAJOR`: Breaking changes
- `MINOR`: New features, backward compatible
- `PATCH`: Bug fixes, backward compatible

### Release Checklist

**Before release:**
- [ ] All tests pass
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Version number bumped
- [ ] Manual testing completed

**Release process:**
1. Create release branch
2. Update version in code
3. Update CHANGELOG.md
4. Create GitHub release
5. Automated builds create binaries

## Community Guidelines

### Communication

**Be respectful:**
- Use inclusive language
- Be patient with newcomers
- Provide constructive feedback
- Assume good intentions

**Be helpful:**
- Answer questions when you can
- Share knowledge and experiences
- Help review pull requests
- Welcome new contributors

### Code of Conduct

**We expect all contributors to:**
- Treat everyone with respect
- Be inclusive and welcoming
- Focus on constructive feedback
- Help maintain a positive environment

**Unacceptable behavior includes:**
- Harassment or discrimination
- Trolling or insulting comments
- Publishing private information
- Any behavior inappropriate for a professional setting

## Getting Help

### For Contributors

**Development questions:**
- Open a discussion on GitHub
- Ask in pull request comments
- Check existing issues and PRs

**Technical issues:**
- Check the troubleshooting guide
- Enable debug mode for investigation
- Share full error messages and logs

### For New Contributors

**Good first issues:**
- Look for "good first issue" label
- Documentation improvements
- Small bug fixes
- Adding examples or tests

**Mentorship:**
- Maintainers are available to help
- Ask questions in issues or discussions
- Request code review feedback

## Recognition

### Contributor Recognition

**Ways we recognize contributors:**
- Listed in README contributors section
- Mentioned in release notes
- GitHub contributor statistics
- Special thanks for major contributions

### Becoming a Maintainer

**Path to maintainership:**
1. Regular, high-quality contributions
2. Understanding of codebase and architecture
3. Helping other contributors
4. Demonstrating good judgment
5. Interest in project's long-term success

## Project Roadmap

### Current Priorities

**Short-term (1-3 months):**
- Performance improvements
- Better error handling
- Enhanced character animations
- More comprehensive tests

**Medium-term (3-6 months):**
- Plugin system architecture
- Multi-language support
- Advanced configuration options
- Integration with more AI providers

**Long-term (6+ months):**
- GUI version
- IDE integrations
- Advanced scripting capabilities
- Enterprise features

### How to Influence Direction

**Your input matters:**
- Vote on feature requests
- Share your use cases
- Participate in discussions
- Contribute to design decisions

## Resources

### Learning Resources

**Go programming:**
- [[Effective Go](https://golang.org/doc/effective_go.html)](https://golang.org/doc/effective_go.html)
- [[Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)](https://github.com/golang/go/wiki/CodeReviewComments)

**Terminal UI development:**
- [[Bubble Tea documentation](https://github.com/charmbracelet/bubbletea)](https://github.com/charmbracelet/bubbletea)
- [[Lip Gloss styling](https://github.com/charmbracelet/lipgloss)](https://github.com/charmbracelet/lipgloss)

**AI integration:**
- [[Google Gemini API docs](https://ai.google.dev/docs)](https://ai.google.dev/docs)
- [[API best practices](https://ai.google.dev/docs/best_practices)](https://ai.google.dev/docs/best_practices)

### Development Tools

**Recommended:**
- VS Code with Go extension
- GoLand IDE
- Terminal with good Unicode support
- Git with proper configuration

**Useful commands:**
```bash
# Format code
go fmt ./...

# Run tests with coverage
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Check for issues
go vet ./...

# Build for multiple platforms
GOOS=linux GOARCH=amd64 go build
GOOS=darwin GOARCH=amd64 go build
GOOS=windows GOARCH=amd64 go build
```

Thank you for contributing to Xang! Your efforts help make this project better for everyone. "