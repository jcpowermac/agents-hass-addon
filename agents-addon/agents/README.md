# Agents CLI for Home Assistant

Run AI agent CLIs (vibe, cursor, opencode) directly in Home Assistant to automate, debug, and manage your smart home.

## Quick Start

1. **Install**: Add this repository to Home Assistant add-on store and install "Agents CLI"
2. **Configure**: Set your preferred agent and API key
3. **Start**: Launch the add-on and open the web terminal
4. **Use**: Type `agent` to start your selected AI assistant

## Configuration

```yaml
# Choose your agent (vibe, cursor, or opencode)
agent_type: vibe

# API key for your selected agent (get from respective provider)
vibe_api_key: "your_api_key_here"
cursor_api_key: "your_api_key_here"
opencode_api_key: "your_api_key_here"

# Optional settings
enable_mcp: true          # Home Assistant integration
terminal_theme: dark      # dark or light
terminal_font_size: 14    # 10-24
session_persistence: true # Keep sessions alive
auto_update: true         # Auto-update agents
```

## Using the Agents

### Web Terminal
- Access via the add-on UI in Home Assistant
- Type `agent` to start your selected AI assistant
- Use `agent-continue` to resume previous sessions
- Type `exit` or `Ctrl+D` to end sessions

### Home Assistant Commands
```bash
# Navigate to config directory
ha-config

# View Home Assistant logs
ha-logs

# Use Home Assistant CLI
ha core logs
ha services call light.toggle
```

## Agent Comparison

| Agent | Best For | Installation |
|-------|----------|--------------|
| **vibe** | General AI assistance, Home Assistant automation | npm (@mistralai/vibe-cli) |
| **cursor** | Code editing, development tasks | Official installer |
| **opencode** | Open-source code analysis | npm (opencode-ai) |

## Troubleshooting

**Agent not responding?**
- Check your API key is correct
- Verify the add-on logs for errors
- Restart the add-on

**Web terminal not loading?**
- Ensure the add-on is running
- Check port 7681 is available
- Clear browser cache

**Home Assistant integration not working?**
- Verify `enable_mcp: true` in config
- Check add-on has proper permissions
- Restart Home Assistant

## Paths

- `/homeassistant` = Your Home Assistant config (same as `/config` in HA)
- `/share` = Shared files
- `/media` = Media files
- All changes persist between add-on restarts

## Support

For help, check the add-on logs or open an issue on GitHub.