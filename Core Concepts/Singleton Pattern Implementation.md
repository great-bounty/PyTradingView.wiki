# Singleton Pattern Implementation

<cite>
**Referenced Files in This Document**   
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py)
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)
- [indicator_registry.py](file://pytradingview/indicators/indicator_registry.py)
- [TVObjectPool.py](file://pytradingview/core/TVObjectPool.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [TVEngineSingleton Implementation](#tvenginesingleton-implementation)
3. [Thread-Safe Initialization](#thread-safe-initialization)
4. [Instance Access via get_instance()](#instance-access-via-get_instance)
5. [Singleton Reset for Testing](#singleton-reset-for-testing)
6. [Application to Core Components](#application-to-core-components)
7. [Usage Examples](#usage-examples)
8. [Common Pitfalls](#common-pitfalls)

## Introduction
The singleton pattern is implemented throughout the PyTradingView application to ensure global consistency of core components. This document details the implementation of the `TVEngineSingleton` mixin class and its application across key system components such as `EventBus` and `TVBridge`. The pattern ensures that only one instance of these critical components exists throughout the application lifecycle, providing centralized control and state management.

## TVEngineSingleton Implementation
The `TVEngineSingleton` mixin class provides a thread-safe implementation of the singleton pattern for indicator engine components. It serves as a base class for various engine components that require global instance consistency.

```mermaid
classDiagram
class TVEngineSingleton {
-_instance : Optional[TVEngineSingleton]
-_lock : Optional[threading.Lock]
+__new__(cls, config : Optional[TVWidgetConfig]) TVEngineSingleton
+get_instance(cls, config : Optional[TVWidgetConfig]) TVEngineSingleton
+reset(cls) None
+setup(indicators_dir : Optional[str], auto_activate : bool, config : Optional[Dict[str, Any]]) TVEngineSingleton
+run(widget_config : Optional[Dict[str, Any]], indicators_dir : Optional[str], on_port : int) None
}
```

**Diagram sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L15-L85)

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L15-L85)

## Thread-Safe Initialization
The `TVEngineSingleton` class implements thread-safe singleton creation through the use of `threading.Lock`. The `__new__` method contains the core initialization guard mechanism that prevents multiple instance creation in concurrent environments.

The implementation follows a double-checked locking pattern:
1. A class-level lock is created on first access
2. The lock is acquired before checking instance existence
3. Instance creation occurs only if no instance exists
4. The same instance is returned for all subsequent requests

This approach ensures that even under high concurrency, only one instance of the singleton will be created, maintaining global consistency across threads.

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L29-L43)

## Instance Access via get_instance()
The `get_instance()` class method serves as the standard way to access singleton instances throughout the application. This method provides a clean, consistent interface for obtaining the singleton instance without requiring direct calls to `__new__`.

When `get_instance()` is called:
- It first checks if an instance already exists
- If no instance exists, it creates one by calling the class constructor
- If an instance already exists, it returns the existing instance
- The method accepts an optional configuration parameter that is only used during the first instantiation

This pattern allows components to safely obtain the singleton instance at any point in the application lifecycle.

```mermaid
sequenceDiagram
participant Client
participant TVEngineSingleton
participant Logger
Client->>TVEngineSingleton : get_instance(config)
TVEngineSingleton->>TVEngineSingleton : Check _instance is None?
alt Instance does not exist
TVEngineSingleton->>TVEngineSingleton : Create new instance
TVEngineSingleton->>TVEngineSingleton : Set _initialized = False
TVEngineSingleton-->>Client : Return new instance
else Instance exists
TVEngineSingleton-->>Client : Return existing instance
end
```

**Diagram sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L45-L57)

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L45-L57)

## Singleton Reset for Testing
The `reset()` class method provides a mechanism to reset the singleton instance, primarily intended for testing purposes. This method allows test suites to start with a clean state by destroying the existing singleton instance.

When `reset()` is called:
- It checks if an instance currently exists
- If the instance has a `deactivate_all` method, it calls this method to properly clean up active indicators
- It sets the `_instance` class variable to `None`
- It logs a warning message about the reset operation

The method includes a clear warning that it should not be used in production environments, as resetting a singleton during normal application operation could lead to unpredictable behavior and state inconsistencies.

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py#L60-L72)

## Application to Core Components
The singleton pattern is applied to several core components beyond the indicator engine, ensuring global consistency across the application architecture.

### EventBus Implementation
The `EventBus` class implements the singleton pattern to provide a centralized event distribution system. It maintains a registry of event subscribers and ensures that all components communicate through a single event bus instance.

```mermaid
classDiagram
class EventBus {
-_instance : Optional[EventBus]
-_subscribers : Dict[EventType, List[Callable]]
-_event_queue : asyncio.Queue
-_running : bool
+get_instance() EventBus
+subscribe(event_type : EventType, callback : Callable) None
+unsubscribe(event_type : EventType, callback : Callable) None
+publish(event_type : EventType, data : Optional[Dict], source : Optional[str]) None
+publish_sync(event_type : EventType, data : Optional[Dict], source : Optional[str]) None
}
```

**Diagram sources**
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py#L54-L215)

### TVBridge Implementation
The `TVBridge` class uses the singleton pattern to manage the connection between Python and Node.js components. It ensures that only one bridge instance handles communication, preventing port conflicts and connection race conditions.

```mermaid
classDiagram
class TVBridge {
-_instance : Optional[TVBridge]
-node_server_port : int
-is_connected_to_node : bool
-bridge_port : int
-bridge_http_app : FastAPI
-start_event : Event
-_config_provider : Optional[TVWidgetConfig]
-_chart_ready_callback : Optional[Callable]
+get_instance() TVBridge
+register_config_provider(config : TVWidgetConfig) None
+register_chart_ready_callback(callback : Callable) None
+start_http_server(on_port : int) None
+connect_to_node_server(max_retries : int, base_delay : float) bool
+call_node_server(params : TVMethodCall) TVMethodResponse
+run(on_port : int) None
}
```

**Diagram sources**
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L26-L323)

### Other Singleton Components
Additional components that implement the singleton pattern include:
- `IndicatorRegistry`: Manages registration and discovery of trading indicators
- `TVObjectPool`: Provides object pooling services with singleton semantics
- `TVSubscribeManager`: Manages subscription state across the application

These implementations follow similar patterns to `TVEngineSingleton`, using class-level instance tracking and `get_instance()` methods for access.

**Section sources**
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py#L54-L215)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L26-L323)
- [indicator_registry.py](file://pytradingview/indicators/indicator_registry.py#L13-L266)
- [TVObjectPool.py](file://pytradingview/core/TVObjectPool.py#L14-L145)

## Usage Examples
Proper singleton usage follows a consistent pattern across the application:

```python
# Correct usage pattern
from pytradingview.indicators.engine.singleton_mixin import TVEngineSingleton

# Obtain the singleton instance
engine = TVEngineSingleton.get_instance(config)

# Use the instance for operations
engine.setup(indicators_dir="./indicators")
engine.run(on_port=8080)

# Access the same instance elsewhere in the application
same_engine = TVEngineSingleton.get_instance()
assert engine is same_engine  # This will be True
```

For components like `EventBus`, the pattern is identical:
```python
from pytradingview.core.TVEventBus import EventBus

# Get the singleton event bus
event_bus = EventBus.get_instance()

# Subscribe to events
async def handle_chart_ready(event):
    print("Chart is ready!")

event_bus.subscribe(EventType.CHART_READY, handle_chart_ready)
```

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py)
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)

## Common Pitfalls
Several common pitfalls should be avoided when working with singletons in this application:

### Circular Dependencies
A common issue occurs when singleton initialization creates circular dependencies. For example, if `TVBridge` requires `EventBus` during initialization, and `EventBus` requires `TVBridge`, a circular dependency is created.

The application avoids this through:
- Deferred initialization using callback registration
- Lazy instantiation of dependent components
- Careful ordering of component startup

### Improper Reset Usage
Using the `reset()` method in production can lead to:
- Loss of application state
- Disconnected components
- Memory leaks from orphaned references

The reset method should only be used in test teardown methods to ensure test isolation.

### Thread Safety Violations
While the core singleton implementation is thread-safe, subclasses must ensure that their initialization code is also thread-safe. This includes:
- Proper synchronization of instance variable initialization
- Avoiding race conditions in setup methods
- Ensuring atomic operations on shared state

**Section sources**
- [singleton_mixin.py](file://pytradingview/indicators/engine/singleton_mixin.py)
- [TVEventBus.py](file://pytradingview/core/TVEventBus.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)