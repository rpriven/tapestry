# Tapestry

**Fabric Pattern Chaining Helper** - An interactive CLI tool for chaining multiple [Fabric](https://github.com/danielmiessler/fabric) AI patterns together.

## Features

- 🎨 **Interactive Pattern Selection** - Fuzzy-find through your fabric patterns with `fzf`
- 🔗 **Pattern Chaining** - Chain multiple patterns together for complex workflows
- 📋 **Smart Clipboard Detection** - Auto-detects URLs, YouTube links, or text
- 🎯 **Multiple Output Modes** - Stream, copy to clipboard, save to file, or export to PDF
- ⚙️  **Configurable** - Automatically finds your fabric directory or lets you specify it
- 🎭 **Beautiful UI** - Powered by [gum](https://github.com/charmbracelet/gum) for a polished experience

## Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/tapestry
cd tapestry

# Make executable
chmod +x tapestry

# Run it!
./tapestry
```

## Installation

### Dependencies

Tapestry requires the following tools:

- **[fabric](https://github.com/danielmiessler/fabric)** - The AI pattern framework
- **[fzf](https://github.com/junegunn/fzf)** - Fuzzy finder for pattern selection
- **[gum](https://github.com/charmbracelet/gum)** - Beautiful terminal UI components
- **xclip** - Clipboard management (usually pre-installed on Linux)

Install dependencies:

```bash
# Install fabric (if not already installed)
go install github.com/danielmiessler/fabric@latest

# Install fzf
# Ubuntu/Debian
sudo apt install fzf

# Arch
sudo pacman -S fzf

# macOS
brew install fzf

# Install gum
# Ubuntu/Debian
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list
sudo apt update && sudo apt install gum

# Arch
sudo pacman -S gum

# macOS
brew install gum

# Install xclip (if not already installed)
sudo apt install xclip   # Ubuntu/Debian
sudo pacman -S xclip     # Arch
```

### System-Wide Installation (Optional)

```bash
# Copy to your PATH
sudo cp tapestry /usr/local/bin/tapestry

# Or link it
sudo ln -s $(pwd)/tapestry /usr/local/bin/tapestry
```

## Usage

### Basic Usage

1. **Copy content to clipboard** (text, URL, or YouTube link)
2. **Run tapestry:**
   ```bash
   ./tapestry
   ```
3. **Select your main pattern** using fuzzy search
4. **Optionally chain additional patterns**
5. **Choose output options** (stream, clipboard, file, PDF)
6. **Confirm and run**

### Command-Line Options

```bash
tapestry                    # Run interactively
tapestry --help             # Show help message
tapestry --config           # Show current configuration
tapestry --set-dir PATH     # Set fabric patterns directory
```

### Configuration

On first run, Tapestry will:
1. Check for fabric at the default location (`~/.config/fabric/patterns`)
2. If not found, prompt you to specify your fabric directory
3. Save this configuration to `~/.config/tapestry/config` for future use

**Config file location:** `~/.config/tapestry/config`
**Log file location:** `~/.local/share/tapestry/tapestry.log`

To change your fabric directory later:
```bash
tapestry --set-dir ~/my/custom/fabric/patterns
```

## Examples

### Example 1: Summarize a YouTube Video

1. Copy a YouTube URL to clipboard: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`
2. Run `tapestry`
3. Select pattern: `summarize`
4. Choose output: "Copy to clipboard"
5. Paste the summary wherever you need it!

### Example 2: Chain Multiple Patterns

Process a URL through multiple transformations:

1. Copy URL to clipboard
2. Run `tapestry`
3. Select first pattern: `extract_article`
4. Chain pattern: `summarize`
5. Chain pattern: `create_summary`
6. Choose output: "Save output to file"
7. Get a comprehensive analysis saved to file!

### Example 3: Export to PDF

1. Copy text to clipboard
2. Run `tapestry`
3. Select pattern: `write_essay`
4. Choose output: "Export to PDF"
5. Get a beautifully formatted PDF!

## Pattern Chaining Workflow

Tapestry shines when you chain patterns together:

```
Input (clipboard)
  → Pattern 1 (extract content)
  → Pattern 2 (analyze)
  → Pattern 3 (summarize)
  → Output (clipboard/file/PDF)
```

Common chains:
- **URL → extract_article → summarize → create_summary** - Deep article analysis
- **YouTube → transcript → summarize → write_essay** - Video to essay
- **Text → analyze_claims → label → write_essay** - Fact-checking workflow
- **Code → analyze_code → improve_prompt → refine** - Code improvement

## Input Types

Tapestry auto-detects your clipboard content:

| Type | Detection | Fabric Flag |
|------|-----------|-------------|
| YouTube URL | `youtube.com` or `youtu.be` | `-y URL --transcript` |
| Regular URL | `https://...` | `-u URL` |
| Text | Anything else | Direct from clipboard |

## Output Modes

Choose one or more output options:

- **Stream** - Display output in real-time as it's generated
- **Copy to clipboard** - Copy result to clipboard for easy pasting
- **Save output to file** - Save to a timestamped file
- **Export to PDF** - Convert output to PDF using LaTeX

## Troubleshooting

### "Fabric patterns directory not found"

Tapestry can't find your fabric patterns. Either:
- Fabric isn't installed, or
- It's installed in a non-default location

**Solution:**
```bash
# Show where fabric is installed
which fabric

# If fabric is installed, find your patterns directory
find ~ -name "patterns" -type d 2>/dev/null | grep fabric

# Set it manually
tapestry --set-dir /path/to/your/fabric/patterns
```

### "Command not found: gum" or "Command not found: fzf"

Install the missing dependencies (see [Installation](#installation) section).

### Clipboard is empty warning

Make sure you've copied something to your clipboard before running tapestry.

You can bypass this warning and continue anyway if you want to type input directly.

### Log Files

Check the log file for detailed error information:
```bash
tail -f ~/.local/share/tapestry/tapestry.log
```

## Development

### Project Structure

```
tapestry/
├── tapestry           # Main executable script
├── README.md          # This file
├── .gitignore         # Git ignore rules
└── archive/           # Old script versions (not in git)
```

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Credits

- Built for [Fabric](https://github.com/danielmiessler/fabric) by Daniel Miessler
- Uses [fzf](https://github.com/junegunn/fzf) for fuzzy finding
- Uses [gum](https://github.com/charmbracelet/gum) for beautiful UI

## License

MIT License - feel free to use and modify as needed!

## Changelog

### v1.0.0 (2025-11-01)
- Initial release
- Interactive pattern selection with fzf
- Pattern chaining support
- Smart clipboard detection (text, URL, YouTube)
- Multiple output modes (stream, clipboard, file, PDF)
- Configurable fabric directory with auto-detection
- Beautiful UI with gum
- Comprehensive logging

---

**Made with ❤️ for the Fabric community**
