# Installation and Setup

<cite>
**Referenced Files in This Document**   
- [README.md](file://README.md)
- [pyproject.toml](file://pyproject.toml)
- [requirements.txt](file://requirements.txt)
- [requirements-dev.txt](file://requirements-dev.txt)
- [setup.py](file://setup.py)
- [pytradingview/indicators/indicator_engine.py](file://pytradingview/indicators/indicator_engine.py)
- [pytradingview/core/TVWidgetConfig.py](file://pytradingview/core/TVWidgetConfig.py)
- [pytradingview/indicators/engine/runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py)
- [CONTRIBUTING.md](file://CONTRIBUTING.md)
</cite>

## Table of Contents
1. [Installation Methods](#installation-methods)
2. [Development Environment Setup](#development-environment-setup)
3. [Dependency Configuration](#dependency-configuration)
4. [Integration with TradingView Advanced Charts](#integration-with-tradingview-advanced-charts)
5. [TVEngine Initialization and Verification](#tvengine-initialization-and-verification)
6. [Troubleshooting Common Issues](#troubleshooting-common-issues)

## Installation Methods

The PyTradingView library can be installed through multiple methods to accommodate different use cases and development workflows. The library requires Python 3.8 or higher, as specified in the project configuration.

### Installing from PyPI

The recommended method for installing PyTradingView is through the Python Package Index (PyPI) using pip. This approach provides the stable release version of the library with all dependencies automatically resolved.

```bash
pip install pytradingviewlib
```

This command installs the latest published version of PyTradingView from PyPI, making it immediately available for use in your Python environment. The package name `pytradingviewlib` is used on PyPI to distinguish it from potential naming conflicts.

**Section sources**
- [README.md](file://README.md#L29-L35)
- [pyproject.toml](file://pyproject.toml#L6-L7)

### Installing from Source

For users who need the latest development features or wish to contribute to the project, installing directly from the source repository is recommended. This method provides access to the most recent code changes and allows for modification of the library itself.

To install from source, first clone the repository and then install the package in editable mode:

```bash
git clone https://github.com/great-bounty/pytradingview.git
cd pytradingview
pip install -e .
```

The `-e` flag creates an editable installation, meaning that changes to the source code will be immediately reflected without requiring a reinstallation. This is particularly useful for development and debugging purposes.

**Section sources**
- [README.md](file://README.md#L37-L43)
- [setup.py](file://setup.py#L1-L12)

## Development Environment Setup

Setting up a proper development environment is essential for contributing to the PyTradingView project or extending its functionality for custom use cases.

### Installing Development Dependencies

The project includes a comprehensive set of development tools for testing, code quality assurance, and documentation. These can be installed using the `[dev]` extras syntax, which automatically installs both the main package and development dependencies:

```bash
pip install -e ".[dev]"
```

Alternatively, the development dependencies can be installed from the requirements files:

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

The development dependencies include pytest for testing, black for code formatting, ruff for linting, mypy for type checking, and other tools that ensure code quality and consistency.

```mermaid
flowchart TD
A[Clone Repository] --> B[Create Virtual Environment]
B --> C[Install Dependencies]
C --> D[Run Verification Tests]
D --> E[Start Development]
C --> C1[Install Main Dependencies]
C --> C2[Install Development Tools]
C1 --> D
C2 --> D
```

**Diagram sources**
- [CONTRIBUTING.md](file://CONTRIBUTING.md#L34-L59)
- [requirements-dev.txt](file://requirements-dev.txt#L1-L17)

**Section sources**
- [CONTRIBUTING.md](file://CONTRIBUTING.md#L34-L59)
- [requirements-dev.txt](file://requirements-dev.txt#L1-L17)

## Dependency Configuration

PyTradingView relies on several key dependencies that enable its core functionality for interacting with TradingView charts and processing financial data.

### Core Dependencies

The library requires the following core dependencies, as specified in the `pyproject.toml` file:

- **FastAPI**: Provides the web server framework for the bridge between Python and JavaScript
- **uvicorn**: ASGI server for running the FastAPI application
- **websocket-client**: Enables WebSocket communication with the TradingView widget
- **pandas**: Data manipulation and analysis library for handling financial time series data
- **aiohttp**: Asynchronous HTTP client/server framework
- **pandas-ta**: Technical analysis library for implementing trading indicators

These dependencies are automatically installed when using pip to install the package. The minimum required versions ensure compatibility with the library's features while allowing for reasonable flexibility in the user's environment.

### Configuration Management

The library includes a configuration management system through the `TVWidgetConfig` class, which handles widget initialization parameters. The default configuration includes settings for symbol, interval, theme, locale, and other display options.

```python
DEFAULT_CONFIG: Dict[str, Any] = {
    "symbol": "BTCUSDT",
    "interval": "1D",
    "theme": "Dark",
    "locale": "zh",
    "fullScreen": True,
    "debug": False,
    "autosize": True,
    "timezone": "Asia/Shanghai"
}
```

Users can override these defaults by providing a custom configuration dictionary when initializing the engine.

```mermaid
classDiagram
class TVWidgetConfig {
+DEFAULT_CONFIG : Dict[str, Any]
+__init__(config : Optional[Dict[str, Any]])
+update(config : Dict[str, Any])
+get(key : str, default : Any)
+set(key : str, value : Any)
+to_dict()
+validate()
}
TVEngine --> TVWidgetConfig : "uses"
```

**Diagram sources**
- [pytradingview/core/TVWidgetConfig.py](file://pytradingview/core/TVWidgetConfig.py#L23-L33)
- [pytradingview/indicators/indicator_engine.py](file://pytradingview/indicators/indicator_engine.py#L28-L72)

**Section sources**
- [pyproject.toml](file://pyproject.toml#L27-L34)
- [pytradingview/core/TVWidgetConfig.py](file://pytradingview/core/TVWidgetConfig.py#L23-L33)

## Integration with TradingView Advanced Charts

Integrating PyTradingView with TradingView Advanced Charts requires proper configuration of the widget and establishing a connection between the Python backend and the JavaScript frontend.

### Widget Configuration

The integration process begins with configuring the TradingView widget to communicate with the Python server. The library uses a bridge pattern to facilitate communication between the Python application and the TradingView JavaScript library.

The configuration process involves:
1. Setting up the widget with appropriate parameters (symbol, interval, theme, etc.)
2. Establishing a WebSocket connection between the frontend and backend
3. Registering callbacks for chart events and data updates
4. Initializing the indicator engine to process and display trading signals

The `TVBridge` class handles the communication between Python and JavaScript, exposing Python methods to the frontend and receiving events from the chart widget.

### Connection Establishment

The connection is established when the `TVEngine` is initialized and the `run()` method is called. This starts the FastAPI server and uvicorn, creating an endpoint that the TradingView widget can connect to via WebSocket.

The bridge service registers configuration providers and chart ready callbacks, ensuring that the widget is properly configured and that the engine responds to chart initialization events.

**Section sources**
- [pytradingview/indicators/engine/runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L110-L159)
- [pytradingview/core/TVBridge.py](file://pytradingview/core/TVBridge.py#L77-L79)

## TVEngine Initialization and Verification

The `TVEngine` class serves as the main entry point for the PyTradingView library, providing a singleton pattern implementation that ensures a single instance manages all interactions with TradingView charts.

### Engine Initialization

The TVEngine follows a modular design with several key components:
- **Singleton Management**: Ensures global unique instance
- **Module Loading**: Handles loading of indicator modules
- **Indicator Management**: Manages activation and deactivation of indicators
- **Configuration Management**: Handles widget and engine configuration
- **Remote Call**: Supports Electron IPC for remote control
- **Event-driven Architecture**: Uses EventBus for communication

To initialize the engine:

```python
from pytradingview import TVEngine

# Get singleton instance
engine = TVEngine.get_instance()

# Configure and run the engine
engine.setup('./indicators', config={'symbol': 'BTCUSDT'}).run()
```

The `setup()` method configures the engine with the indicators directory and optional configuration parameters, while the `run()` method starts the bridge service and begins listening for chart events.

### Verification of Installation

To verify a successful installation and connection, users can perform a basic connectivity test by initializing the engine and checking its status:

```python
# Get engine instance
engine = TVEngine.get_instance()

# Check if engine is properly initialized
if engine._initialized:
    print("PyTradingView engine initialized successfully")
    
# Get engine status
status = engine.remote_get_status()
print(f"Engine status: {status}")
```

The engine emits log messages during startup that can be used to verify successful initialization:

```
INFO: Starting Indicator Engine...
INFO: Widget config: {'symbol': 'BTCUSDT', 'interval': '1D', ...}
INFO: TVEngine singleton initialized
```

These logs confirm that the engine has started, the configuration has been loaded, and the singleton instance has been created.

```mermaid
sequenceDiagram
participant User as "User Code"
participant Engine as "TVEngine"
participant Bridge as "TVBridge"
participant Widget as "TradingView Widget"
User->>Engine : get_instance()
Engine->>Engine : Create singleton instance
User->>Engine : setup(indicators_dir, config)
Engine->>Engine : Update configuration
Engine->>Engine : Load indicators
User->>Engine : run()
Engine->>Bridge : register_config_provider()
Engine->>Bridge : register_chart_ready_callback()
Engine->>Bridge : run()
Bridge->>Bridge : start_http_server()
Bridge->>Widget : Establish WebSocket connection
Widget->>Engine : Chart ready event
Engine->>Engine : Initialize charts and indicators
```

**Diagram sources**
- [pytradingview/indicators/indicator_engine.py](file://pytradingview/indicators/indicator_engine.py#L28-L72)
- [pytradingview/indicators/engine/runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L99-L159)

**Section sources**
- [pytradingview/indicators/indicator_engine.py](file://pytradingview/indicators/indicator_engine.py#L28-L72)
- [pytradingview/indicators/engine/runtime_mixin.py](file://pytradingview/indicators/engine/runtime_mixin.py#L19-L347)

## Troubleshooting Common Issues

### Dependency Conflicts

Dependency conflicts can occur when other packages in the environment require different versions of shared dependencies. To resolve these issues:

1. Use a virtual environment to isolate the PyTradingView installation
2. Check for version conflicts using `pip check`
3. Update all packages to compatible versions
4. Consider using `pip-tools` to manage dependency resolution

### Missing Packages

If you encounter missing package errors, ensure that:
- You have installed the package using the correct name (`pytradingviewlib`)
- Your Python environment is activated (if using virtual environments)
- You have internet connectivity for package downloads
- Your pip version is up to date

### Platform-Specific Challenges

On Windows systems, you may encounter issues with long file paths. To resolve this:
- Enable long path support in Windows
- Install the package in a directory with a short path
- Use the Windows Subsystem for Linux (WSL) for development

On macOS, ensure that you have the latest version of Xcode command line tools installed, as some dependencies may require compilation.

### Connection Issues

If the connection between Python and the TradingView widget fails:
- Verify that the FastAPI server is running
- Check that the WebSocket connection is established
- Ensure that the widget configuration matches the expected format
- Verify that the port is not blocked by a firewall

**Section sources**
- [README.md](file://README.md#L22-L27)
- [pyproject.toml](file://pyproject.toml#L10)
- [CONTRIBUTING.md](file://CONTRIBUTING.md#L34-L59)