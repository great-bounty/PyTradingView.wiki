# Real-time Data Streaming

<cite>
**Referenced Files in This Document**   
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Subscriber Management Pattern](#subscriber-management-pattern)
3. [Subscription Lifecycle Management](#subscription-lifecycle-management)
4. [BADatafeed Integration with Real-time Sources](#badatafeed-integration-with-real-time-sources)
5. [Common Issues and Error Handling](#common-issues-and-error-handling)
6. [Best Practices for High-Frequency Scenarios](#best-practices-for-high-frequency-scenarios)
7. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on implementing real-time data streaming in the PyTradingView framework using the `subscribeBars` and `unsubscribeBars` methods. The system enables real-time bar updates for financial charts through a robust subscription management architecture that tracks active listeners using unique `listenerGuid` identifiers and delivers updates via the `onTick` callback mechanism. The implementation supports integration with WebSocket and other real-time data sources, providing a foundation for high-performance trading applications that require low-latency market data delivery.

## Subscriber Management Pattern
The real-time data streaming system implements a subscriber management pattern that uses the `listenerGuid` parameter to uniquely identify and track active subscriptions. This GUID-based tracking system allows the framework to maintain a registry of active subscribers, enabling precise control over subscription lifecycle management and efficient delivery of real-time updates.

```mermaid
classDiagram
class TVDatafeed {
+_subscribers : Dict[str, Any]
+subscribeBars()
+unsubscribeBars()
}
class Subscriber {
+symbolInfo : TVLibrarySymbolInfo
+resolution : ResolutionString
+onTick : TVSubscribeBarsCallback
+onReset : Callable[[], None]
}
TVDatafeed "1" *-- "0..*" Subscriber : contains
TVDatafeed --> TVLibrarySymbolInfo : references
Subscriber --> TVSubscribeBarsCallback : invokes
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L163)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py#L38-L38)

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py#L40-L48)

## Subscription Lifecycle Management
The subscription lifecycle is managed through the `subscribeBars` and `unsubscribeBars` methods, which handle registration, real-time data delivery, and cleanup operations. When a client subscribes to real-time bars, the system registers the subscription with all necessary context including symbol information, resolution, callback functions, and the unique listener GUID.

```mermaid
sequenceDiagram
participant Client
participant BADatafeed
participant TVDatafeed
participant WebSocket
Client->>BADatafeed : subscribeBars()
BADatafeed->>TVDatafeed : super().subscribeBars()
TVDatafeed->>TVDatafeed : Store subscriber in _subscribers
BADatafeed->>WebSocket : Establish connection
WebSocket->>BADatafeed : Real-time data received
BADatafeed->>BADatafeed : Process new bar
BADatafeed->>Client : onTick(new_bar)
Client->>BADatafeed : unsubscribeBars()
BADatafeed->>TVDatafeed : Remove from _subscribers
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)

## BADatafeed Integration with Real-time Sources
The BADatafeed implementation demonstrates how to integrate with real-time data sources such as WebSocket connections. The `subscribeBars` method in BADatafeed extends the base TVDatafeed implementation by adding logic to establish connections to external data providers and process incoming real-time data streams.

```mermaid
flowchart TD
Start([subscribeBars Called]) --> ValidateInput["Validate Input Parameters"]
ValidateInput --> RegisterSubscriber["Register Subscriber in Base Class"]
RegisterSubscriber --> StartWebSocket["Initiate WebSocket Connection"]
StartWebSocket --> WebSocketConnected{"WebSocket Connected?"}
WebSocketConnected --> |Yes| ListenForData["Listen for Real-time Data"]
WebSocketConnected --> |No| HandleConnectionError["Handle Connection Failure"]
ListenForData --> DataReceived{"Data Received?"}
DataReceived --> |Yes| ProcessBar["Process Bar Data"]
ProcessBar --> InvokeCallback["Call onTick Callback"]
InvokeCallback --> ContinueListening["Continue Listening"]
DataReceived --> |No| CheckConnection["Check Connection Status"]
CheckConnection --> ConnectionActive{"Connection Active?"}
ConnectionActive --> |Yes| ListenForData
ConnectionActive --> |No| End([Subscription Ended])
HandleConnectionError --> End
ContinueListening --> ListenForData
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L45-L163)

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L25-L172)

## Common Issues and Error Handling
Several common issues can arise in real-time data streaming implementations, including memory leaks from uncleaned subscribers, missed updates due to callback errors, and improper handling of resolution changes. The framework provides mechanisms to address these issues through proper lifecycle management and error handling patterns.

```mermaid
flowchart TD
A[Subscription Issue] --> B{Issue Type}
B --> C[Memory Leak]
B --> D[Missed Updates]
B --> E[Resolution Change]
C --> F["Uncleaned subscribers in _subscribers dictionary"]
F --> G["Ensure unsubscribeBars is always called"]
G --> H["Implement connection timeout handling"]
D --> I["onTick callback errors"]
I --> J["Wrap callback in try-catch"]
J --> K["Log errors without stopping stream"]
K --> L["Implement retry logic for failed updates"]
E --> M["onResetCacheNeededCallback not handled"]
M --> N["Call onReset when resolution changes"]
N --> O["Refresh chart data after resolution change"]
O --> P["Update subscriber configuration"]
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)

## Best Practices for High-Frequency Scenarios
For high-frequency trading scenarios, several best practices should be followed to ensure thread safety, handle backpressure, and maintain connection reliability. These practices are critical for maintaining system stability and data integrity when processing high volumes of real-time market data.

```mermaid
graph TB
A[High-Frequency Best Practices] --> B[Thread Safety]
A --> C[Backpressure Handling]
A --> D[Connection Recovery]
B --> B1["Use thread-safe data structures"]
B --> B2["Synchronize access to shared resources"]
B --> B3["Implement message queues for cross-thread communication"]
C --> C1["Implement rate limiting"]
C --> C2["Use buffering strategies"]
C --> C3["Prioritize recent data during congestion"]
C --> C4["Drop stale updates when behind"]
D --> D1["Implement exponential backoff"]
D --> D2["Maintain connection state"]
D --> D3["Automatically re-subscribe after reconnect"]
D --> D4["Validate data continuity after recovery"]
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L142-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L107-L128)

## Conclusion
The real-time data streaming implementation in PyTradingView provides a robust foundation for delivering market data updates to financial charts. By leveraging the `subscribeBars` and `unsubscribeBars` methods with the `listenerGuid` tracking system and `onTick` callback mechanism, developers can create responsive trading applications that handle real-time data efficiently. The BADatafeed example demonstrates proper integration patterns with external data sources like WebSocket connections, while the comprehensive error handling and best practices ensure reliability even in high-frequency trading scenarios. Proper lifecycle management, thread safety, and connection recovery mechanisms are essential for maintaining data integrity and system stability in production environments.