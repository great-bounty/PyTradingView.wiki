# Custom Datafeed Integration

<cite>
**Referenced Files in This Document**   
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py)
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py)
- [TVCallbacks.py](file://pytradingview/datafeed/TVCallbacks.py)
- [TVInterfaces.py](file://pytradingview/datafeed/TVInterfaces.py)
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py)
- [TVQuotes.py](file://pytradingview/datafeed/TVQuotes.py)
- [TVBridge.py](file://pytradingview/core/TVBridge.py)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Data Structures](#core-data-structures)
3. [Required Methods for Custom Datafeed Implementation](#required-methods-for-custom-datafeed-implementation)
4. [Implementation Example](#implementation-example)
5. [Advanced Topics](#advanced-topics)
6. [Security Considerations](#security-considerations)
7. [Performance Optimization](#performance-optimization)
8. [Testing and Development](#testing-and-development)
9. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive guidance on implementing custom datafeed integrations with PyTradingView by extending the TVDatafeed class. The framework enables developers to connect to various market data sources and deliver real-time and historical financial data to TradingView charts. The implementation requires understanding of key data structures, required interface methods, and the TVBridge communication system that connects Python backend with web frontend components.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L46-L162)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L26-L172)

## Core Data Structures

### TVBar for OHLCV Data
The TVBar class represents a single bar of OHLCV (Open, High, Low, Close, Volume) data for a specific time period. This structure is fundamental for both historical data retrieval and real-time bar updates.

```mermaid
classDiagram
class TVBar {
+int time
+float open
+float high
+float low
+float close
+Optional[float] volume
+to_dict() dict
}
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L10-L49)

### TVSymbolInfo for Instrument Metadata
The TVLibrarySymbolInfo class contains comprehensive metadata about trading instruments, including exchange information, trading sessions, price formatting, and supported resolutions. This information is crucial for proper chart configuration and display.

```mermaid
classDiagram
class TVLibrarySymbolInfo {
+str name
+str description
+str type
+str session
+str exchange
+str listed_exchange
+Timezone timezone
+SeriesFormat format
+int pricescale
+int minmov
+Optional[str] ticker
+Optional[bool] has_intraday
+Optional[List[ResolutionString]] supported_resolutions
+Optional[int] volume_precision
}
```

**Diagram sources**
- [TVSymbolInfo.py](file://pytradingview/datafeed/TVSymbolInfo.py#L59-L167)

### TVDatafeedConfiguration
This configuration object defines the capabilities and options supported by the datafeed implementation, including available exchanges, supported timeframes, and feature flags.

```mermaid
classDiagram
class TVDatafeedConfiguration {
+Optional[List[TVExchange]] exchanges
+Optional[List[ResolutionString]] supported_resolutions
+Optional[bool] supports_marks
+Optional[bool] supports_time
+Optional[bool] supports_timescale_marks
+Optional[List[TVDatafeedSymbolType]] symbols_types
+Optional[Dict[str, str]] symbols_grouping
}
```

**Diagram sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L135-L162)

## Required Methods for Custom Datafeed Implementation

### onReady Method
The onReady method provides datafeed configuration to the TradingView library. This method should return a TVDatafeedConfiguration object that specifies the capabilities of your datafeed implementation.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L63-L70)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L46-L50)

### searchSymbols Method
This method enables symbol search functionality in the TradingView interface. It should return a list of TVSearchSymbolResultItem objects matching the user's search criteria.

```mermaid
sequenceDiagram
participant UI as "TradingView UI"
participant Datafeed as "Custom Datafeed"
UI->>Datafeed : searchSymbols(userInput, exchange, symbolType)
Datafeed->>Datafeed : Filter symbols based on criteria
Datafeed->>UI : onResult(results)
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L74-L83)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L51-L77)

### resolveSymbol Method
The resolveSymbol method converts a symbol name into complete instrument metadata by returning a TVLibrarySymbolInfo object. This information is used to configure the chart properly.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L85-L94)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L79-L110)

### getBars Method
This method retrieves historical bar data for a specified symbol, timeframe, and time range. It should return both the bar data and metadata about the result set.

```mermaid
sequenceDiagram
participant Chart as "TradingView Chart"
participant Datafeed as "Custom Datafeed"
Chart->>Datafeed : getBars(symbolInfo, resolution, periodParams)
Datafeed->>MarketAPI : Request historical data
MarketAPI-->>Datafeed : Return OHLCV data
Datafeed->>Datafeed : Transform to TVBar objects
Datafeed->>Chart : onResult(bars, metadata)
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L96-L106)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L111-L137)

### subscribeBars Method
This method establishes a subscription for real-time bar updates. The implementation should maintain subscriber state and push new bars to the onTick callback when they become available.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L108-L123)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L143-L163)

## Implementation Example

### Complete Custom Datafeed Class
The following example demonstrates a complete implementation of a custom datafeed class that connects to a market data API, transforms the data into the required format, and pushes updates through the TVBridge system.

```mermaid
classDiagram
class CustomMarketDatafeed {
+TVDatafeedConfiguration _configuration
+Dict[str, Any] _subscribers
+Dict[str, Any] _quote_subscribers
+__init__()
+onReady(callback)
+searchSymbols(userInput, exchange, symbolType, onResult)
+resolveSymbol(symbolName, onResolve, onError, extension)
+getBars(symbolInfo, resolution, periodParams, onResult, onError)
+subscribeBars(symbolInfo, resolution, onTick, listenerGuid, onResetCacheNeededCallback)
+unsubscribeBars(listenerGuid)
+_connect_to_market_api()
+_transform_api_data(raw_data)
+_push_realtime_update(bar)
+_handle_network_reconnection()
}
CustomMarketDatafeed --|> TVDatafeed : "extends"
```

**Diagram sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L26-L172)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L46-L162)

### Data Transformation Process
The data transformation process converts raw market data from the external API into the TVBar format required by TradingView.

```mermaid
flowchart TD
Start([Raw Market Data]) --> Validate["Validate Data Integrity"]
Validate --> FormatCheck{"Data Format Correct?"}
FormatCheck --> |No| HandleError["Log Error and Skip"]
FormatCheck --> |Yes| Transform["Transform to TVBar Format"]
Transform --> TimeConversion["Convert Timestamp to UTC"]
TimeConversion --> PriceScale["Apply Price Scaling"]
PriceScale --> VolumeCheck["Validate Volume Data"]
VolumeCheck --> Complete["Create TVBar Object"]
Complete --> End([Ready for Charting])
HandleError --> End
```

**Section sources**
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L10-L49)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L120-L134)

## Advanced Topics

### Handling Different Timeframes
The framework supports multiple timeframes through the ResolutionString type. Custom datafeeds must properly handle various resolution formats including minute-based (1, 5, 15), hourly (60, 240), and daily/weekly/monthly (1D, 1W, 1M) intervals.

**Section sources**
- [TVTypes.py](file://pytradingview/datafeed/TVTypes.py#L8-L10)
- [TVDataStructures.py](file://pytradingview/datafeed/TVDataStructures.py#L145-L155)

### Subscription Lifecycle Management
Proper management of subscription lifecycles is critical for resource efficiency and preventing memory leaks. The framework provides unsubscribe methods that should be implemented to clean up resources when users navigate away from charts.

```mermaid
sequenceDiagram
participant Chart as "TradingView Chart"
participant Datafeed as "Custom Datafeed"
participant WebSocket as "Market Data WebSocket"
Chart->>Datafeed : subscribeBars()
Datafeed->>WebSocket : Connect if not already connected
Datafeed->>Datafeed : Store subscription reference
Chart->>Datafeed : unsubscribeBars()
Datafeed->>Datafeed : Remove subscription reference
Datafeed->>WebSocket : Disconnect if no remaining subscriptions
```

**Diagram sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L125-L129)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L158-L162)

### Error Recovery for Network Interruptions
Robust error recovery mechanisms are essential for maintaining data integrity during network interruptions. The implementation should include automatic reconnection logic with exponential backoff and proper error handling.

```mermaid
flowchart TD
Start([Network Request]) --> Execute["Execute API Call"]
Execute --> Success{"Request Successful?"}
Success --> |Yes| Complete["Process Data"]
Success --> |No| Backoff["Apply Exponential Backoff"]
Backoff --> RetryCount{"Max Retries Exceeded?"}
RetryCount --> |Yes| Fail["Return Error to Client"]
RetryCount --> |No| Wait["Wait Before Retry"]
Wait --> Execute
Complete --> End([Success])
Fail --> End
```

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L139-L141)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L139-L141)

## Security Considerations
When implementing custom datafeeds, security considerations are paramount, especially when handling API keys and sensitive market data. API credentials should be stored securely using environment variables or secure configuration management systems rather than hardcoding them in source files. All network communications should use HTTPS/TLS encryption to protect data in transit. Additionally, implement proper input validation to prevent injection attacks and ensure that error messages do not leak sensitive information about the internal system architecture.

**Section sources**
- [TVBridge.py](file://pytradingview/core/TVBridge.py#L48-L54)
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L35-L44)

## Performance Optimization
High-frequency data streaming requires careful performance optimization. Implement efficient data caching strategies using appropriate data structures to minimize memory usage when storing large historical datasets. For real-time updates, consider using asynchronous programming patterns to prevent blocking operations. Optimize data serialization and deserialization processes, and implement data compression when appropriate. Use connection pooling for database access and implement efficient algorithms for data processing and transformation.

**Section sources**
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L57-L58)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L117-L122)

## Testing and Development
Effective testing of custom datafeeds involves simulating various market conditions and edge cases. Implement unit tests for data transformation logic and integration tests for API connectivity. Use mock objects to simulate market data APIs during development to avoid rate limiting and costs. Create test scenarios that cover normal operation, network failures, data anomalies, and high-load conditions. The framework's logging capabilities should be leveraged to monitor datafeed behavior during testing.

**Section sources**
- [BADatafeed.py](file://pytradingview/datafeed/BADatafeed.py#L178-L215)
- [TVDatafeed.py](file://pytradingview/datafeed/TVDatafeed.py#L59)

## Conclusion
Implementing custom datafeed integrations with PyTradingView requires understanding the framework's architecture and properly implementing the required interfaces. By extending the TVDatafeed class and implementing the necessary methods, developers can connect to various market data sources and deliver both historical and real-time financial data to TradingView charts. Attention to data structure requirements, proper error handling, security considerations, and performance optimization is essential for creating robust and reliable datafeed implementations.