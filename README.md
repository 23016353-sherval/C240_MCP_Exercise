# MCP Python Server

This project implements a Model Context Protocol (MCP) server using Python and FastMCP. The server provides various utility tools that can be invoked through the MCP protocol.

## Features

The server includes 4 main tools:

### 1. `say_hello`
- **Description**: Say hello to someone
- **Parameters**: 
  - `name` (str): The name of the person to greet
- **Returns**: A personalized greeting message

### 2. `list_directory`
- **Description**: List the contents of a directory
- **Parameters**: 
  - `directory_path` (str): Path to the directory to list
- **Returns**: List of files and directories, or error message
- **Error Handling**: Handles FileNotFoundError and PermissionError

### 3. `get_weather`
- **Description**: Fetches current weather for a given city or country using wttr.in
- **Parameters**: 
  - `location` (str): Name of the city or country (e.g., 'Paris', 'Singapore', 'Sydney')
- **Returns**: Plain-text weather summary with temperature and conditions
- **Example**: `Sydney: ⛅️  +16°C`

### 4. `list_details`
- **Description**: List directory contents with detailed information
- **Parameters**: 
  - `directory_path` (str): Path to the directory to analyze
- **Returns**: List of items with details including:
  - Name
  - Size (in bytes)
  - Type (file or directory)
  - Last modified timestamp
- **Error Handling**: Handles permission errors and invalid paths

## Requirements

- Python 3.7+
- `mcp` library
- `requests` library
- `pathlib` (built-in)
- `datetime` (built-in)
- `os` (built-in)

## Installation

1. Install required dependencies:
```bash
pip install mcp requests
```

2. Clone or download the project files

## Usage

### Running the Server

Start the MCP server:
```bash
python my_mcp_server.py
```

The server will start and listen for MCP protocol messages via stdio.

### Example Tool Invocations

Once the server is running, you can invoke tools through MCP clients:

```python
# Get weather for Sydney
get_weather("Sydney")
# Returns: "Sydney: ⛅️  +16°C"

# Say hello
say_hello("Alice")
# Returns: "Hello, Alice! Welcome to MCP."

# List directory contents
list_directory(".")
# Returns: ['file1.py', 'file2.txt', 'folder1']

# Get detailed directory listing
list_details(".")
# Returns: [{'name': 'file1.py', 'size': 1234, 'type': 'file', 'last_modified': '2025-08-04 15:30:00'}, ...]
```

## Project Structure

```
mcp-exercise/
├── my_mcp_server.py       # Main MCP server implementation
├── basic_list_dir.py      # Basic directory listing utility
├── adv_list_dir.py        # Advanced directory listing utility
├── README.md              # This file
└── __pycache__/           # Python cache directory
```

## API Reference

### Weather API
The weather functionality uses the [wttr.in](https://wttr.in) service, which provides weather information in a simple text format.

### Error Handling
All tools include comprehensive error handling for common issues:
- File/directory not found
- Permission denied
- Network connectivity issues (for weather)
- Invalid input parameters

## Development

To extend this server with additional tools:

1. Define a new function with the `@server.tool()` decorator
2. Add appropriate docstring describing the tool's purpose
3. Include proper type hints for parameters and return values
4. Implement error handling for expected failure cases

Example:
```python
@server.tool()
def my_new_tool(param: str) -> str:
    """Description of what this tool does"""
    try:
        # Implementation here
        return result
    except Exception as e:
        return f"Error: {e}"
```

## License

This project is for educational purposes as part of the C240 AI Essentials course.
