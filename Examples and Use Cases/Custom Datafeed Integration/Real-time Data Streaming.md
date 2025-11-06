# Real-time Data Streaming

<cite>
**Referenced Files in This Document**   
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py)
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py)
- [TVMarks.py](file://pytradingview/datafeed/TVMarks.py)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py)
- [TVSubscription.py](file://pytradingview/core/TVSubscription.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Architecture](#core-architecture)
3. [WebSocket Connection Management](#websocket-connection-management)
4. [Real-time Bar Updates](#real-time-bar-updates)
5. [Streaming Quotes Implementation](#streaming-quotes-implementation)
6. [Time-based Marks Broadcasting](#time-based-marks-broadcasting)
7. [Subscription Lifecycle Management](#subscription-lifecycle-management)
8. [TVBridge Integration](#tvbridge-integration)
9. [Memory Management and Synchronization](#memory-management-and-synchronization)
10. [Complete Implementation Example](#complete-implementation-example)

## Introduction
This document provides comprehensive guidance on implementing real-time data streaming capabilities in custom TradingView datafeeds. It covers the complete workflow from establishing WebSocket connections to market data providers, processing tick data into OHLCV bars, and efficiently broadcasting updates to multiple charts through the TVBridge system. The documentation focuses on practical implementation patterns using the PyTradingView framework, with emphasis on proper subscription management, memory efficiency, and synchronization across concurrent clients.

## Core Architecture
The real-time data streaming system in PyTradingView follows a modular architecture centered around the TVDatafeed base class, which implements the TradingView datafeed API contracts. The architecture separates concerns into distinct components for data retrieval, processing, and distribution, enabling efficient handling of real-time market data.

```mermaid
graph TD
subgraph "Data Source"
WS[WebSocket Connection]
Provider[Market Data Provider]
end
subgraph "PyTradingView Framework"
DF[Custom Datafeed]
SM[TVSubscribeManager]
TB[TVBridge]
TV[TradingView Widget]
end
WS --> |Raw Tick Data| DF
DF --> |Processed Bars| SM
DF --> |Quote Updates| SM
DF --> |Time Marks| SM
SM --> |Broadcast| TB
TB --> |Push Updates| TV
style DF fill:#f9f,stroke:#333
style SM fill:#bbf,stroke:#333
style TB fill:#f96,stroke:#333
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L46-L161)
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py#L5-L107)

## WebSocket Connection Management
Establishing and maintaining reliable WebSocket connections to market data providers is critical for real-time data streaming. The connection management system must handle reconnection logic, message ordering, and error recovery to ensure data integrity.

The framework provides a foundation for WebSocket integration through the `BADatafeed` class, which inherits from `TVDatafeed`. When implementing real-time data feeds, the `subscribeBars` method serves as the entry point for establishing WebSocket connections. This method receives the symbol information, resolution, and callback function for delivering new bars.

Connection resilience is achieved through exponential backoff retry mechanisms and message sequencing to maintain proper ordering. The system should validate incoming messages for continuity and request historical data to fill any gaps that occur during connection interruptions. Message deduplication is also essential to prevent duplicate bar updates from affecting chart accuracy.

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L122)

## Real-time Bar Updates
Processing incoming tick data into OHLCV bars at various timeframes requires careful aggregation logic to ensure accurate representation of market activity. The bar aggregation system must handle the conversion of raw tick data into properly formatted bars that conform to the TradingView datafeed specification.

The `TVBar` data structure defines the format for bar data, containing time (in milliseconds since Unix epoch), open, high, low, close prices, and optional volume information. When implementing real-time bar updates, the system should maintain state for the current bar being formed and emit it when the timeframe completes or when a new tick arrives that belongs to the next bar period.

Bar aggregation must account for timezone considerations, as TradingView expects bar times in UTC. For daily, weekly, and monthly bars, the time field should represent the trading day at 00:00 UTC rather than the session start time. The aggregation logic should also handle edge cases such as partial bars at market open and closed markets during holidays.

```mermaid
flowchart TD
Start([Tick Data Received]) --> Validate["Validate Tick Data"]
Validate --> CurrentBar{"Current bar exists?"}
CurrentBar --> |No| CreateBar["Create new bar<br/>time = floor(timestamp)"]
CurrentBar --> |Yes| SamePeriod{"Tick in current period?"}
CreateBar --> UpdateBar
SamePeriod --> |Yes| UpdateBar["Update bar values:<br/>high = max(high, price)<br/>low = min(low, price)<br/>close = price<br/>volume += size"]
SamePeriod --> |No| EmitBar["Emit completed bar"]
EmitBar --> CreateBar
UpdateBar --> CheckComplete{"Bar complete?"}
CheckComplete --> |No| WaitForNextTick["Wait for next tick"]
CheckComplete --> |Yes| EmitBar
WaitForNextTick --> End([Processing Complete])
EmitBar --> End
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L10-L38)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)

## Streaming Quotes Implementation
Real-time quote updates provide current market prices to TradingView widgets through the TVQuotes system. The implementation involves subscribing to quote data from market providers and formatting it according to the TradingView quote data structure.

The `TVDatafeedQuoteValues` class defines the properties for quote data, including last price (lp), bid, ask, spread, price change (ch), price change percentage (chp), and volume. These values are packaged in a `TVQuoteData` object with a status code ("ok" or "error") and the symbol name.

The `subscribeQuotes` method in the datafeed implementation manages the subscription lifecycle for real-time quotes. It stores the callback function and symbol list in the `_quote_subscribers` dictionary, allowing the system to push updates to all active subscribers. When new quote data arrives from the market provider, the system iterates through relevant subscribers and invokes their callback functions with the updated quote information.

Quote updates should be rate-limited to prevent overwhelming the client, typically with a maximum frequency of 100ms between updates. The system should also implement backpressure handling to manage situations where quote updates arrive faster than they can be processed.

```mermaid
classDiagram
class TVQuoteData {
+s : QuoteStatus
+n : str
+v : Union[TVDatafeedQuoteValues, dict]
+__init__(s, n, v)
}
class TVDatafeedQuoteValues {
+ch : float
+chp : float
+short_name : str
+exchange : str
+description : str
+lp : float
+ask : float
+bid : float
+spread : float
+open_price : float
+high_price : float
+low_price : float
+prev_close_price : float
+volume : float
+original_name : str
+__init__(**kwargs)
}
TVQuoteData --> TVDatafeedQuoteValues : "contains"
class TVDatafeed {
+subscribeQuotes(symbols, fastSymbols, onRealtimeCallback, listenerGUID)
+unsubscribeQuotes(listenerGUID)
+_quote_subscribers : Dict[str, Any]
}
TVDatafeed --> TVQuoteData : "emits"
```

**Diagram sources**
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py#L9-L75)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L142-L155)

## Time-based Marks Broadcasting
Time-based marks provide visual indicators on specific bars or the timescale, enhancing chart analysis with event annotations. The system supports two types of marks: `TVMark` for bar-level annotations and `TVTimescaleMark` for timescale annotations.

`TVMark` objects are displayed on specific bars and can include text, labels, colors, and optional images. They are particularly useful for marking significant events such as earnings reports, news events, or technical pattern completions. The mark data includes an ID, time (Unix timestamp in seconds), color, text content, label, and optional styling properties.

`TVTimescaleMark` objects appear on the time axis and are ideal for marking recurring events, holidays, or session boundaries. They support tooltips with multiple text lines and various shapes (circle, earningUp, earningDown, earning). These marks help traders quickly identify important dates on the chart timeline.

The datafeed implementation can push marks through the `getMarks` and `getTimescaleMarks` methods, which are called by TradingView when the visible range changes. For real-time applications, marks can be dynamically generated based on incoming event data and broadcast to all subscribed charts.

```mermaid
classDiagram
class TVMark {
+id : Union[str, int]
+time : int
+color : Union[MarkColor, Dict[str, str]]
+text : str
+label : str
+labelFontColor : str
+minSize : int
+borderWidth : Optional[int]
+hoveredBorderWidth : Optional[int]
+imageUrl : Optional[str]
+showLabelWhenImageLoaded : bool
+__init__(id, time, color, text, label, labelFontColor, minSize, **kwargs)
}
class TVTimescaleMark {
+id : Union[str, int]
+time : int
+color : str
+label : str
+tooltip : List[str]
+labelFontColor : Optional[str]
+shape : Optional[TimeScaleMarkShape]
+imageUrl : Optional[str]
+showLabelWhenImageLoaded : Optional[bool]
+__init__(id, time, color, label, tooltip, **kwargs)
}
class TVDatafeed {
+getMarks(symbolInfo, from_, to, onDataCallback, resolution)
+getTimescaleMarks(symbolInfo, from_, to, onDataCallback, resolution)
+supports_marks : bool
+supports_timescale_marks : bool
}
TVDatafeed --> TVMark : "provides"
TVDatafeed --> TVTimescaleMark : "provides"
```

**Diagram sources**
- [TVMarks.py](file://pytradingview/datafeed/TVMarks.py#L10-L95)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L51-L71)

## Subscription Lifecycle Management
Efficient management of symbol subscriptions is crucial for performance and resource utilization in real-time data systems. The subscription management system handles the lifecycle of data subscriptions, ensuring that resources are properly allocated and released when charts subscribe to or unsubscribe from market data.

The `TVSubscribeManager` class implements a publish-subscribe pattern for event distribution. It maintains dictionaries of event handlers (`_event_handlers` and `_async_event_handlers`) and provides methods for subscribing, publishing, and unsubscribing from events. The manager supports both synchronous and asynchronous event handling, allowing for flexible integration with different types of data processing workflows.

The `TVSubscription` class represents an individual subscription and extends `TVObject` to integrate with the remote procedure call system. It tracks the subscription state through the `_is_subscribed` flag and manages the callback function in `_event_callback`. The subscription lifecycle follows a clear pattern: subscribe → receive updates → unsubscribe, with proper error handling at each stage.

When implementing subscription management, it's important to handle edge cases such as duplicate subscriptions, concurrent access from multiple threads, and cleanup of abandoned subscriptions. The system should also implement reference counting to allow multiple charts to share a single data connection to the market provider, reducing bandwidth and connection overhead.

```mermaid
sequenceDiagram
participant C as Chart
participant SM as TVSubscribeManager
participant DF as Datafeed
participant WS as WebSocket
C->>SM : subscribe(event, handler)
SM->>SM : Store handler in _event_handlers
C->>DF : subscribeBars(symbol, resolution, onTick, guid)
DF->>WS : Establish connection to market data
WS->>DF : Stream tick data
DF->>DF : Aggregate ticks into bars
DF->>SM : publish('bar_update', bar_data)
SM->>SM : Iterate through _event_handlers
SM->>C : Invoke handler with bar_data
C->>DF : unsubscribeBars(guid)
DF->>WS : Close connection if no other subscribers
DF->>SM : unsubscribe('bar_update', handler)
SM->>SM : Remove handler from _event_handlers
```

**Diagram sources**
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py#L5-L107)
- [TVSubscription.py](file://pytradingview/core/TVSubscription.py#L13-L82)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)

## TVBridge Integration
The TVBridge system serves as the communication layer between the Python backend and the TradingView frontend, enabling real-time data push from the server to the client. It implements an HTTP server using FastAPI that handles RPC calls and facilitates bidirectional communication.

The bridge operates on two ports: the node server port (default 6002) for receiving connections from the frontend, and the bridge port (default 6100) for serving the HTTP API. The connection establishment follows a handshake protocol where the frontend connects to `/connect/from/nd` and the bridge responds with its port information.

Once connected, the system uses the `/web/call/py` endpoint to receive RPC calls from the frontend and the `/py/call/web` endpoint to initiate calls from Python to JavaScript. The `call_node_server` method in TVBridge handles outgoing calls, while `_handle_web_to_python_call` processes incoming requests. This bidirectional communication enables real-time data push from the server to multiple connected charts.

The bridge also manages the widget lifecycle through the `register_chart_ready_callback` method, which allows the backend to respond when a chart is fully initialized and ready to receive data. This callback mechanism ensures that data updates are only sent to properly initialized charts, preventing race conditions and data inconsistencies.

```mermaid
sequenceDiagram
participant FE as Frontend
participant BR as TVBridge
participant DF as Datafeed
FE->>BR : POST /connect/from/nd
BR-->>FE : {bridge_port : 6100}
FE->>BR : POST /web/call/py {method : "widgetInitConfig"}
BR->>BR : _handle_widget_call()
BR-->>FE : Configuration data
loop Real-time Updates
DF->>BR : call_node_server(params)
BR->>FE : POST /py/call/web params
FE-->>BR : Response
end
```

**Diagram sources**
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L25-L322)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L46-L161)

## Memory Management and Synchronization
Effective memory management and synchronization are critical when broadcasting real-time updates to multiple charts or indicators. The system must handle concurrent access to shared data structures, prevent memory leaks, and manage backpressure to maintain performance under high load.

The framework addresses these concerns through several mechanisms. The `TVSubscribeManager` uses thread-safe data structures and proper locking to ensure that event handlers are safely added and removed during concurrent operations. The `_cleanup_tasks` set in TVSubscribeManager automatically removes completed asynchronous tasks, preventing memory accumulation over time.

For backpressure handling, the system should implement queue-based buffering with configurable limits. When the processing rate cannot keep up with incoming data, excess messages should be either dropped (for non-critical updates) or batched together. The `publish_async` method in TVSubscribeManager creates asyncio tasks for each handler and tracks them in `_cleanup_tasks`, ensuring that completed tasks are properly cleaned up.

Memory efficiency is further enhanced by using object pooling patterns and reusing data structures where possible. For example, `TVBar` objects can be reused after they are no longer needed, reducing garbage collection overhead. The system should also implement proper cleanup of abandoned subscriptions and close WebSocket connections when they are no longer required by any active charts.

**Section sources**
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py#L5-L107)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L25-L322)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L55-L57)

## Complete Implementation Example
The following example demonstrates a complete implementation of a real-time datafeed that connects to a live market data source, processes tick data into bars, and broadcasts updates to TradingView charts. The implementation includes reconnection logic, proper subscription management, and error handling.

The example extends the `BADatafeed` class and overrides key methods to provide real functionality. The `subscribeBars` method establishes a WebSocket connection to the market provider and starts listening for tick data. As ticks arrive, they are aggregated into OHLCV bars according to the requested resolution. Completed bars are then pushed to all subscribed charts through the callback mechanism.

The implementation includes comprehensive error handling and reconnection logic to maintain data integrity during network interruptions. It also implements proper cleanup in `unsubscribeBars` to release resources when charts are closed or symbols are changed. The system handles multiple concurrent subscriptions efficiently by sharing a single WebSocket connection for the same symbol and resolution.

```mermaid
flowchart TD
Start([System Start]) --> Init["Initialize Datafeed"]
Init --> Config["Configure Supported Resolutions<br/>and Exchanges"]
Config --> Wait["Wait for subscribeBars calls"]
subgraph "Subscription Handling"
Wait --> SubReq{"subscribeBars called?"}
SubReq --> |Yes| CheckExist{"Subscription exists?"}
CheckExist --> |No| CreateConn["Create WebSocket connection<br/>if not already established"]
CreateConn --> StoreSub["Store subscription in _subscribers"]
StoreSub --> StartStream["Start streaming tick data"]
StartStream --> ProcessTicks["Process incoming tick data"]
ProcessTicks --> Aggregate["Aggregate ticks into bars"]
Aggregate --> Emit["Emit completed bars via onTick"]
Emit --> Loop["Continue until unsubscribe"]
Loop --> Unsub{"unsubscribeBars called?"}
Unsub --> |Yes| RemoveSub["Remove subscription from _subscribers"]
RemoveSub --> CloseConn["Close WebSocket if no other subscribers"]
CloseConn --> Wait
Unsub --> |No| ProcessTicks
end
style SubReq fill:#f96,stroke:#333
style Emit fill:#6f9,stroke:#333
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L284-L297)