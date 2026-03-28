# Changelog

## 1.0.0 (2024-03-28)

### Initial Release

- Created multi-agent CLI add-on supporting vibe, cursor, and opencode
- Based on the claudecode add-on structure by Robson Felix
- Added agent selection configuration option
- Implemented dynamic agent-specific environment setup
- Added API key configuration for each agent type
- Created comprehensive documentation
- Maintained all original features (web terminal, MCP integration, session persistence)

### Features

- **Multi-Agent Support**: Choose between vibe, cursor, or opencode CLIs
- **Web Terminal Access**: Access agents through web-based terminal interface
- **Home Assistant Integration**: Full MCP integration for HA control
- **Persistent Sessions**: Optional tmux-based session persistence
- **Customizable Interface**: Dark/light theme and font size options
- **Auto-Updates**: Automatic agent updates when enabled

### Breaking Changes

- Changed add-on slug from `claudecode` to `agents`
- Renamed configuration options to be agent-agnostic
- Updated all labels and metadata to reflect multi-agent nature

### Known Issues

- Agent-specific MCP integration needs to be implemented
- Some advanced agent features may require additional configuration

## Migration from ClaudeCode

If you were using the original claudecode add-on:

1. Backup your existing configuration
2. Install the new Agents CLI add-on
3. Update your configuration to select `vibe` as the agent type
4. Copy your API key to the `vibe_api_key` field
5. Restart the add-on

The new add-on maintains the same web terminal interface and Home Assistant integration, so your workflow should remain unchanged.