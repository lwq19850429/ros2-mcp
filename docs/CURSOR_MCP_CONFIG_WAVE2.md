# Cursor MCP Configuration for ros2-mcp (Wave 2)

Extended copy-paste configurations for various development scenarios.

## VS Code MCP Config

```json
{
  "mcpServers": {
    "ros2-mcp": {
      "command": "ros2-mcp",
      "args": ["serve"],
      "env": {
        "ROS2_MCP_MODE": "mock",
        "ROS2_MCP_MOCK_TOPICS": "/cmd_vel,/scan,/imu"
      }
    }
  }
}
```

## WSL2 ROS2 Setup

```json
{
  "mcpServers": {
    "ros2-mcp": {
      "command": "wsl",
      "args": ["ros2-mcp", "serve"],
      "env": {
        "ROS2_MCP_MODE": "live",
        "ROS2_MCP_MASTER_URI": "http://localhost:11311",
        "DISPLAY": ":0"
      }
    }
  }
}
```

## Docker Compose Integration

```yaml
# docker-compose.mcp.yml
services:
  ros2-mcp:
    image: mergeos/ros2-mcp:latest
    environment:
      - ROS2_MCP_MODE=mock
      - ROS2_MCP_MOCK_TOPICS=/topic1,/topic2
    volumes:
      - ./examples:/app/examples
```

## Pre-built Config Snippets

### Minimal (just topic list)
```json
{"mcpServers":{"ros2-mcp":{"command":"ros2-mcp","args":["serve"],"env":{"ROS2_MCP_MODE":"mock"}}}}
```

### Full (all tools with mock data)
```json
{
  "mcpServers": {
    "ros2-mcp": {
      "command": "ros2-mcp",
      "args": ["serve", "--mock-all"],
      "env": {
        "ROS2_MCP_MODE": "mock",
        "ROS2_MCP_MOCK_TOPICS": "/cmd_vel,/scan,/imu,/joint_states",
        "ROS2_MCP_MOCK_SERVICES": "/add_two_ints,/spawn",
        "ROS2_MCP_MOCK_NODES": "turtlesim,nodesim"
      },
      "disabled": false,
      "autoApprove": ["ros2_topic_list", "ros2_topic_echo"]
    }
  }
}
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Connection refused | Check ROS2 master URI or switch to mock mode |
| Tool not found | Ensure `ros2-mcp` is installed and in PATH |
| Mock data empty | Set `ROS2_MCP_MOCK_TOPICS` environment variable |
| Permission denied | Run with `sudo` or fix ROS2 workspace permissions |
