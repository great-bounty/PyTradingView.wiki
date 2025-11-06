# Real-time Data Streaming

<cite>
**Referenced Files in This Document**   
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Streaming Components](#core-streaming-components)
3. [Bar Subscription Management](#bar-subscription-management)
4. [Quote Subscription Management](#quote-subscription-management)
5. [Data Structures for Streaming](#data-structures-for-streaming)
6. [Timestamp and Partial Bar Handling](#timestamp-and-partial-bar-handling)
7. [Connection Management and Health Monitoring](#connection-management-and-health-monitoring)
8. [Performance Considerations](#performance-considerations)
9. [Subscription Lifecycle and Cleanup](#subscription-lifecycle-and-cleanup)
10. [Debugging and Monitoring](#debugging-and-monitoring)

## Introduction
This document provides comprehensive guidance on implementing real-time data streaming in PyTradingView, focusing on the core mechanisms for delivering live market data to TradingView charts. The system is built around the TVDatafeed class which implements the TradingView datafeed API specification, enabling real-time updates for both price bars and quotes. The implementation supports various data sources including WebSocket APIs, message queues, and database change streams, with robust subscription management and connection health monitoring.

## Core Streaming Components

The real-time data streaming architecture in PyTradingView is centered around the TVDatafeed class which implements three key interfaces: TVIExternalDatafeed, TVIDatafeedChartApi, and TVIDatafeedQuotesApi. These interfaces provide the foundation for real-time data delivery, with the TVDatafeed class serving as the primary entry point for subscription management.

```mermaid
classDiagram
class TVDatafeed {
+_configuration : TVDatafeedConfiguration
+_subscribers : Dict[str, Any]
+_quote_subscribers : Dict[str, Any]
+subscribeBars()
+unsubscribeBars()
+subscribeQuotes()
+unsubscribeQuotes()
}
class TVIExternalDatafeed {
<<interface>>
+onReady()
}
class TVIDatafeedChartApi {
<<interface>>
+subscribeBars()
+unsubscribeBars()
}
class TVIDatafeedQuotesApi {
<<interface>>
+subscribeQuotes()
+unsubscribeQuotes()
}
TVDatafeed --|> TVIExternalDatafeed
TVDatafeed --|> TVIDatafeedChartApi
TVDatafeed --|> TVIDatafeedQuotesApi
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L46-L161)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L13-L91)

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L161)

## Bar Subscription Management

### subscribeBars Implementation
The `subscribeBars` method establishes real-time connections for candle data updates. It takes a symbol information object, resolution string, callback function, listener GUID, and a cache reset callback. The method stores subscription details in an internal dictionary using the listener GUID as the key, enabling efficient subscription management and cleanup.

```mermaid
sequenceDiagram
participant Client
participant TVDatafeed
participant DataSource
Client->>TVDatafeed : subscribeBars(symbolInfo, resolution, onTick, listenerGuid)
TVDatafeed->>TVDatafeed : Store subscription in _subscribers
TVDatafeed->>DataSource : Establish real-time connection
loop Data Streaming
DataSource->>TVDatafeed : New bar data
TVDatafeed->>TVDatafeed : Validate bar integrity
TVDatafeed->>TVDatafeed : Format timestamp in UTC milliseconds
TVDatafeed->>Client : onTick(TVBar)
end
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L108-L122)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L40-L43)

### onTick Callback Processing
The `onTick` callback receives TVBar objects containing OHLCV data for the specified symbol and resolution. When implementing real-time data sources, the callback should be invoked with complete bar objects. For partial bars (in-progress candles), the system should update the current bar until it closes, at which point a complete bar is pushed to the callback.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L108-L122)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py#L38-L38)

## Quote Subscription Management

### subscribeQuotes Implementation
The `subscribeQuotes` method manages real-time quote updates for one or more symbols. It accepts lists of regular and fast symbols, a real-time callback, and a listener GUID. Fast symbols typically represent instruments requiring higher update frequency. The method stores subscription details in the `_quote_subscribers` dictionary for efficient management.

```mermaid
sequenceDiagram
participant Client
participant TVDatafeed
participant QuoteSource
Client->>TVDatafeed : subscribeQuotes(symbols, fastSymbols, onRealtimeCallback, listenerGUID)
TVDatafeed->>TVDatafeed : Store subscription in _quote_subscribers
TVDatafeed->>QuoteSource : Connect to quote data stream
loop Quote Streaming
QuoteSource->>TVDatafeed : Real-time quote data
TVDatafeed->>TVDatafeed : Validate quote values
TVDatafeed->>TVDatafeed : Format quote timestamps
TVDatafeed->>Client : onRealtimeCallback(TVQuoteData[])
end
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L144-L155)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L83-L86)

### onRealtimeCallback Processing
The `onRealtimeCallback` receives arrays of TVQuoteData objects containing current market quotes. Each quote contains a status, symbol name, and TVDatafeedQuoteValues with current price data. The callback should be invoked whenever there are updates to the quoted prices, with special attention to handling fast symbols that may require more frequent updates.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L144-L155)
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py#L9-L52)

## Data Structures for Streaming

### TVBar Structure
The TVBar class represents a single candle/bar with OHLCV data. The time attribute must be in UTC milliseconds since Unix epoch. For daily, weekly, and monthly bars, the time should represent the trading day at 00:00 UTC rather than the session start time.

```mermaid
classDiagram
class TVBar {
+time : int
+open : float
+high : float
+low : float
+close : float
+volume : Optional[float]
+to_dict() dict
}
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L10-L48)

### TVDatafeedQuoteValues Structure
The TVDatafeedQuoteValues class contains current price data for a symbol, including last price, bid, ask, spread, and other relevant quote information. All properties are optional but should be populated based on data source capabilities.

```mermaid
classDiagram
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
}
```

**Diagram sources**
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py#L9-L52)

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L10-L48)
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py#L9-L52)

## Timestamp and Partial Bar Handling

### UTC Millisecond Timestamps
All timestamps in the streaming system must be formatted as UTC milliseconds since Unix epoch. This ensures consistent time representation across different timezones and prevents synchronization issues. When receiving data from sources with different timestamp formats, conversion to UTC milliseconds is required before pushing to callbacks.

### Partial Bar Management
For in-progress candles (partial bars), the system should maintain the current bar state and update it with new price information as it arrives. When a new tick arrives that would update the current bar, the high, low, and close values should be updated accordingly, with volume accumulated. The partial bar should be pushed to the onTick callback to reflect the current state.

```mermaid
flowchart TD
Start([New Tick Received]) --> IsSameBar{"Belongs to current bar?"}
IsSameBar --> |Yes| UpdateBar["Update high, low, close, volume"]
UpdateBar --> PushPartial["Push updated bar to onTick"]
IsSameBar --> |No| CompleteBar["Complete current bar"]
CompleteBar --> CreateNew["Create new bar with tick data"]
CreateNew --> PushComplete["Push completed bar to onTick"]
PushPartial --> End([Wait for next tick])
PushComplete --> End
```

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L15-L17)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L108-L122)

## Connection Management and Health Monitoring

### Connection Establishment
When implementing real-time data sources, the subscribeBars and subscribeQuotes methods should establish connections to the appropriate data streams. This may involve connecting to WebSocket APIs, message queues, or database change streams. The connection logic should be implemented in subclasses of TVDatafeed.

### Heartbeat and Reconnection
To maintain connection health, implement heartbeat mechanisms that monitor the data stream for activity. If no data is received within an expected timeframe, initiate reconnection logic. The TVSubscribeManager can be used to coordinate subscription state during reconnection events.

```mermaid
sequenceDiagram
participant Datafeed
participant DataSource
participant Heartbeat
Datafeed->>DataSource : Connect to stream
Datafeed->>Heartbeat : Start monitoring
loop Heartbeat Check
Heartbeat->>Datafeed : Check last message time
alt No recent data
Datafeed->>Datafeed : Initiate reconnection
Datafeed->>DataSource : Reconnect
Datafeed->>Heartbeat : Reset timer
else Data recently received
Heartbeat->>Heartbeat : Continue monitoring
end
end
```

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L108-L122)
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py#L16-L56)

## Performance Considerations

### High-Frequency Data Delivery
For high-frequency data delivery, consider implementing message batching to reduce overhead. Instead of pushing each update individually, collect multiple updates and push them in batches to the callback. This reduces function call overhead and improves overall performance.

### Memory Management
Monitor memory usage when handling high-volume data streams. Implement proper cleanup of old subscription data and use efficient data structures. The TVObjectPool can be leveraged to manage object lifecycle and reduce garbage collection pressure.

```mermaid
flowchart LR
A[Incoming Data Stream] --> B{High Volume?}
B --> |Yes| C[Batch Messages]
C --> D[Process Batch]
D --> E[Push to Callback]
B --> |No| F[Process Individual Message]
F --> E
```

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L55-L57)
- [TVSubscribeManager.py](file://pytradingview/core/TVSubscribeManager.py#L7-L9)

## Subscription Lifecycle and Cleanup

### Listener GUID Management
The listenerGuid parameter in subscription methods serves as a unique identifier for each subscription. It is used to manage the subscription lifecycle, allowing for precise control over subscription cleanup. When implementing custom datafeed classes, ensure that each subscription is assigned a unique GUID.

### Unsubscribe Implementation
The unsubscribeBars and unsubscribeQuotes methods remove subscriptions from the internal tracking dictionaries. Proper cleanup is essential to prevent memory leaks and ensure that data streams are terminated when no longer needed.

```mermaid
sequenceDiagram
participant Client
participant TVDatafeed
Client->>TVDatafeed : unsubscribeBars(listenerGuid)
TVDatafeed->>TVDatafeed : Check if listenerGuid exists
alt Subscription exists
TVDatafeed->>TVDatafeed : Remove from _subscribers
TVDatafeed->>TVDatafeed : Terminate data stream if no other subscriptions
TVDatafeed->>Client : Log unsubscribe event
else Subscription not found
TVDatafeed->>Client : Log warning
end
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L124-L128)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L157-L161)

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L124-L128)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L157-L161)

## Debugging and Monitoring

### Logging Strategy
The implementation includes comprehensive logging using Python's logging module. All subscription and unsubscription events are logged with relevant details, providing visibility into the streaming system's operation. When debugging streaming issues, examine the logs to verify subscription lifecycle events.

### Data Flow Monitoring
To monitor data flow, implement additional logging in the callback handlers to track the frequency and content of received data. This helps identify issues such as delayed updates, missing data, or incorrect formatting.

```mermaid
flowchart TD
A[Data Source] --> B[TVDatafeed]
B --> C{Subscription Active?}
C --> |Yes| D[Process Data]
D --> E[Validate Data]
E --> F[Format Timestamps]
F --> G[Push to Callback]
G --> H[Client Application]
C --> |No| I[Discard Data]
I --> J[Log Warning]
```

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L59-L60)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L123-L124)